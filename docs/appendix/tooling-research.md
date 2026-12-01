# Appendix — Content Tooling & Workflow Research

> **What this is.** A background survey of the Unity content-authoring ecosystem, gathered from primary sources (Unity docs/blogs/e-books, package and tool READMEs, GitHub repos, first-party talks) and reputable practitioner write-ups. Every claim is linked.
>
> **How it relates to the main docs.** The rest of `docs/` is *opinionated* — it makes specific choices. This appendix is the *landscape* behind those choices: the alternatives, the tools, and the sources, so you can revisit a decision with full context. Where the appendix surveys several options and the main docs pick one, the main docs win by default.
>
> **Folder examples are the survey's.** Some snippets below use ecosystem conventions (`Assets/Scripts/`, `Assets/_Project/`, `Data/`); the architecture's own layout is [assemblies-and-folders.md](../architecture/assemblies-and-folders.md) and wins where they differ.
>
> **Scope.** How a team lets designers author large amounts of varied content (items, enemies, abilities, dialogue, levels) with minimal or zero new C# per piece — and the tooling, conventions, ID schemes, validation, migration and editor UX that make that scale.
>
> **Date.** 2026-11-28. Unity versions referenced range from 2020.3 LTS to Unity 6.x (6000.x). Verify API names against your target version.

---

> **Reading note.** This appendix surveys the field and records the *survey's* opinions and recommendations. They appear **throughout** — including but not limited to naming and folder conventions (§1.2), a source-of-truth shape (§2.5), tooling preferences (§6), design guidance (§5.7, §7.6), and a checklist (§9). None of these are this architecture's rules; where the survey and the main docs differ, the main docs win. Two notable conflicts: §1.2's naming/folder advice differs from [assemblies-and-folders.md](../architecture/assemblies-and-folders.md), and §2.5's spreadsheet-first source of truth is optional — this architecture defaults to **SO-native** content (see [content-model.md](../architecture/content-model.md#source-of-truth)).

## TL;DR — the decisions that matter

1. **Pick one source of truth per content domain and make it explicit.** Either the ScriptableObject (SO) is hand-authored and is the truth, or an external table (Google Sheet / Excel / CSV / JSON) is the truth and the SO is a *generated build artifact*. Mixing the two without a rule produces silent data loss on reimport.
2. **Never let raw GUID references be your long-term cross-content key.** GUIDs are fine for hand-wired references inside a small project; for content that is reimported, regenerated, renamed or shipped in patches, carry a **stable string/int ID** and resolve through a registry.
3. **Model effects as composable data**, not as one class per ability. The proven shape is four axes: **Trigger × Target × Effect × Values** (optionally + Condition/Modifier).
4. **Make validation a first-class part of the pipeline** — `OnValidate` for inline feedback, an `AssetPostprocessor`/importer for import-time checks, a project validator (Odin Validator / Tri Project Validator / custom) for the whole project, and `IPreprocessBuildWithReport` as a hard build gate.
5. **Spend on editor UX once and it pays back on every content piece.** Free attribute libraries (Tri-Inspector, NaughtyAttributes, SaintsField) or Odin cover most needs; a per-type "one screen" authoring window + inline sub-asset editing is the high-leverage build.
6. **Design for renames from day one**: `[FormerlySerializedAs]` for fields, `[MovedFrom]` for types, an explicit `schemaVersion` + migration runner for structural change.

---

## 1. ScriptableObject authoring at scale (hundreds/thousands of assets)

### 1.1 The core tension

Unity gives you three ways to persist SO data, each with a different scaling profile:

| Storage | What it is | Scales to | Cost |
|---|---|---|---|
| **One `.asset` per SO** | `[CreateAssetMenu]` + `AssetDatabase.CreateAsset` | Thousands, but Project window clutter and slow bulk IO | Easy to find/merge individually; one file per item |
| **Sub-assets in one `.asset`** | One main SO file holding N child SOs via `AddObjectToAsset` | Hundreds per file; good for a tightly-coupled set (e.g. a dialogue graph's nodes) | Fewer files; but harder to address individually and **not editable by default** (see 1.4) |
| **A collection/catalog asset** | One SO with a `List<ItemDefinition>` + dictionary lookup | The whole DB as one asset | Great runtime lookup; huge single file, merge conflicts, and every reference points at the catalog |

First-party framing: the Unity e-book **"Create modular game architecture in Unity with ScriptableObjects"** and its companion demo **PaddleGameSO** cover data containers, delegate objects, event channels, enums-as-SOs and runtime sets.
- Blog: https://unity.com/blog/engine-platform/6-ways-scriptableobjects-can-benefit-your-team-and-your-code
- Demo repo: https://github.com/UnityTechnologies/PaddleGameSO
- Ryan Hipple's Unite Austin 2017 talk (the canonical SO-architecture talk): https://www.youtube.com/watch?v=raQ3iHhE_Kk and https://github.com/roboryantron/Unite2017

A practical hybrid that most large teams converge on:

- **One `.asset` per *authored definition*** (item, enemy, ability, card) so each is independently addressable, reviewable and mergeable.
- **A generated registry/catalog SO** that holds references to all of them, rebuilt by an editor tool, for O(1) runtime lookup by ID. (Bronson Zgeb's "Scriptable Object Asset Registry" pattern; Eshan Naithani's `ItemCatalog`.) See §3.
- **Sub-assets** only for objects that are meaningless alone (graph nodes, per-card effect instances).

### 1.2 Folder & naming conventions

Unity's own guidance is to *document* the convention and stay consistent, and to avoid spaces in file/folder names:
- https://unity.com/how-to/organizing-your-project
- "Why folder structures matter" (group by purpose/feature, name assets to communicate intent, and *also* use Addressables groups/labels): https://unity.com/blog/engine-platform/why-folder-structures-matter

Practical convention that fits data-driven content (adapted from the Unity style guide and the community style guides):

```
Assets/_Project/
  Data/
    Items/            ItemDefinition.asset, HealthPotion.asset, IronSword.asset ...
    Enemies/          EnemyDefinition.asset ...
    Abilities/
    Effects/          (shared primitive effects, if not sub-assets)
    Registries/       ItemRegistry.asset (generated)
  Scripts/
    Data/             the SO *classes* (ItemDefinition.cs ...)
```

- **One SO class per file, file name == class name** (Unity requirement for MonoBehaviours; strongly recommended for SOs).
- **PascalCase, no spaces, no underscores** for asset names except for variants (`IronSword_Cursed`) — Unity naming guidance.
- Keep the class definition (`ItemDefinition.cs`) and the instances (`Data/Items/*.asset`) in separate trees; the folder names the type, so the asset name is just the instance name.
- Example repo/style guides: https://github.com/timdhoffmann/unity-project-style-guide , https://devforgeunity.com/unity-naming-convention-reference

### 1.3 Addressables groups for content

Addressables groups are the *runtime* organisational unit (they determine AssetBundles), so they must not be confused with your authoring folder layout.
- Unity's official guidance: create bundles of assets you expect to **load and unload together**; use logical, meaningful group names; consider labels + `Pack Together By Label` for content that grows (e.g. an event's cosmetics). https://unity.com/blog/engine-platform/addressables-planning-and-best-practices
- `AssetReference` / `AssetReferenceT<T>` fields on SOs and MonoBehaviours let designers assign addressable assets with drag/drop, without forcing them into memory. https://docs.unity.cn/Packages/com.unity.addressables@1.20/manual/AddressableAssetsDevelopmentCycle.html
- For a loot table, store the **ID/key** and load the addressable on demand rather than holding direct references; release when the UI closes (memory).
- Unity staff note: projects with **thousands of groups** are normal; don't fear group count, fear *loading unrelated things together*. https://discussions.unity.com/t/using-multiple-addressable-settings-groups-labels/1697860
- Unity's Addressables **Analyze** tool and the Addressables Report's "Potential Issues" tab (duplicated assets) are your lint for bundling. https://discussions.unity.com/t/effective-asset-management-in-unity-with-addressables/1621379
- For inspecting built Addressables/player content without the Editor, Unity ships **UnityDataTools** (CLI → SQLite). https://github.com/Unity-Technologies/UnityDataTools

### 1.4 Sub-assets: one asset file holding many SOs

**Mechanics (first-party).**
- Create the container SO with `ScriptableObject.CreateInstance<T>()` then `AssetDatabase.CreateAsset(main, path)`.
- Add children with `AssetDatabase.AddObjectToAsset(child, containerOrPath)`.
- Read all objects in a file with `AssetDatabase.LoadAllAssetsAtPath(path)`; test with `AssetDatabase.IsSubAsset(obj)`.
- Delete a child with `Object.DestroyImmediate(child, allowDestroyingAssets: true)` (the `true` is essential) — otherwise you leave dangling sub-assets.
- Docs: https://docs.unity.com/en-us/engine/7000.0/manual/assets-and-media/asset-database/customizing-workflow
- API: https://docs.unity3d.com/6000.6/Documentation/ScriptReference/AssetDatabase.IsSubAsset.html
- A scripted importer adds sub-assets via `AssetImportContext.AddObjectToAsset(...)` + `SetMainObject(...)`; only the main object can become a prefab.

**The big caveat.** Sub-assets are only reliably supported for `.asset` files and a few imported asset types (FBX etc.). Community consensus (Unity forum) is that adding a ScriptableObject sub-asset to an arbitrary custom extension via a `ScriptedImporter` tends to render **greyed-out / non-editable** in the Inspector, and only `.asset` files are "supposed" to have arbitrary sub-assets. https://discussions.unity.com/t/import-scriptableobject-as-part-of-other-asset/941806
→ **Practical rule:** if you want designers to edit children inline, host them as sub-assets of a `.asset` (main object), or expose an inline editor (see §6), rather than relying on a custom-extension importer to make them editable.

**Tooling for sub-assets.**
- **SubAssetEditor** (mob-sakai): add/remove/rename sub-assets, drag assets in, convert references into sub-assets, hide/show. https://github.com/mob-sakai/SubAssetEditor
- **UnityExtensions.InspectInline** (garettbass): `[InspectInline]` draws the referenced object's inspector inline and can embed it as a sub-asset. https://github.com/garettbass/UnityExtensions.InspectInline
- **scriptableobject-propertydrawer**: create/edit sub-assets from a button next to the field. https://github.com/felipemcoliveira/scriptableobject-propertydrawer
- **Eyas's write-up** on all the places an SO can live (standalone asset, sub-asset, scene) and when each is appropriate: https://blog.eyas.sh/2020/09/where-scriptableobjects-live/
- Worked card-game example (polymorphic SO array stored as sub-assets + a `ReorderableList` editor): https://stackoverflow.com/questions/62768791/

**Tradeoffs.**
- ✅ Fewer files, atomic save, "the whole thing is one logical object", natural fit for graphs.
- ✅ Avoids project-tree pollution for many small parts.
- ❌ A single file becomes a merge hotspot; per-child diffs are harder.
- ❌ Not individually addressable/referenceable from the Project window without custom UI.
- ❌ Editing requires a custom inspector/inline editor or an external tool.
- ❌ `LoadAllAssetsAtPath` loads everything in the file.

### 1.5 Databases / registries / browsers (turn "many assets" into "a managed set")

- **ScriptableObjectDatabase** (platinio): define an item type + a database type, fill via a dedicated editor window, query by name/ID at runtime, and use a dropdown selector attribute instead of manual asset references. https://github.com/platinio/Unity-ScriptableObjectDatabase
- **ScriptableObjectCollection** (Bruno Mikos / "SOCollection"): group SOs into a collection, expose by code, generate nice inspectors. (Listed in awesome-unity3d: https://github.com/insthync/awesome-unity3d)
- **ScriptableObject Browser** (huchi57): a 3-column EditorWindow to search/create/browse/edit all SO instances by type — no `CreateAssetMenu` needed. https://github.com/huchi57/ScriptableObjectBrowser
- **Scriptable Sheets** (Luna Wolf Studios, paid, editor-only): the "spreadsheet view of SOs" — one row per asset, sort/filter/bulk edit/copy-paste, Google Sheets import, sub-assets, Addressables, `SerializeReference`. https://lunawolfstudios.com/scriptable-sheets
- **DataForge LITE** (free, editor-only): edit SOs like a spreadsheet, one row per asset, one column per field, inline editing + Undo. (Listed in awesome-unity3d.)
- **EasyCS** (free): "ScriptableObjects Creator" editor window to search/create any SO; also a data-oriented actor-component framework with stable entity IDs. https://github.com/Watcher3056/EasyCS

---

## 2. External data → Unity (Google Sheets, CSV, JSON, YAML, TOML, DB)

### 2.1 First decide: is the SO the source of truth or a generated artifact?

This is the single most important pipeline decision.

- **SO-as-source-of-truth**: designers edit `.asset` files in Unity. Pros: native, typed, no importer. Cons: poor bulk editing, painful diff/merge at scale, non-technical staff need Unity.
- **External-table-as-source-of-truth, SO generated**: designers edit Excel/Sheets/CSV/JSON; an importer *bakes* SOs (or generated C# + data). Pros: bulk editing, collaboration, review in a familiar tool, CI-friendly. Cons: you must never hand-edit the generated asset; re-import can clobber; you need ID stability and validation.

Practitioner consensus (Unity forum thread on reading Excel in 2023): keep Excel/Sheets as the **source of truth** and treat CSV/JSON as *output*, or convert to SO. https://discussions.unity.com/t/is-it-possible-for-unity-to-read-an-excel-spreadsheet-in-2023/916361

> If you generate SOs from an external table, **make the generated file visually distinct** (a `Generated/` folder, a header comment, a `[GeneratedCode]`-style marker, or a `generatedAt`/`sourceHash` field) and have CI/validation refuse to treat hand edits as authoritative. Otherwise the next bake silently destroys them.

### 2.2 Formats and their fit

| Format | Best for | Notes / tools |
|---|---|---|
| **CSV/TSV** | Flat tables exported from Excel/Sheets | Ubiquitous; no types; needs a schema convention (header row + type row) |
| **Excel `.xlsx`** | Non-technical designers | Needs a reader (ExcelDataReader/NPOI) or a bake step outside Unity |
| **Google Sheets** | Live collaboration, remote designers | OAuth or public "publish to web" CSV; many Unity importers |
| **JSON** | Nested data, interchange, runtime | `JsonUtility` is limited (no dictionaries, no polymorphism); use Newtonsoft for real schemas |
| **YAML** | Human-readable nested config, git-friendly | YamlDotNet; a paid YAML→SO importer exists |
| **TOML** | Simple config | No first-party Unity support; use a .NET TOML lib (Tomlyn) via NuGetForUnity |
| **Protobuf / flatbuffers / msgpack** | Very large data, small footprint, fast load, schema evolution | Luban can emit these; `protobuf-unity` compiles `.proto` in-editor |

### 2.3 The mechanisms

**(a) `ScriptedImporter` — the "the file *is* an asset" approach.**
Register an extension, implement `OnImportAsset`, build SO(s) from the file. Unity re-runs it whenever the source changes.
- Docs: https://docs.unity.com/en-us/engine/7000.0/manual/assets-and-media/import-assets/scripted-importers
- API + example: https://docs.unity.com/en-us/engine/7000.0/script-reference/unityeditor/assetimporters/scriptedimporter
- Worked CSV→SO example: https://blog.barboza.io/post/localizations-in-unity-part-2
- Worked GeoJSON/KML→SO example: https://note.com/upfrontier/n/n1f7df8c9c7d0?hl=en
- **Determinism & dependencies matter**: importers must be deterministic, and if they read external files you must register the dependency (`context.DependsOnArtifact(...)`, or `GatherDependenciesFromSourceFile`) or Unity won't reimport when the dependency changes. https://docs.unity.com/en-us/engine/6000.3/manual/assets-and-media/import-assets/scripted-importers

**(b) `AssetPostprocessor` — hook an existing importer's before/after.**
Good for "after any texture/model imports, validate/normalise". Can also generate assets dynamically during import. Same docs page as above.

**(c) An editor window / menu "bake" tool.**
The most common pattern for table→SO: an `EditorWindow` (or menu item) that downloads/reads the source, parses it, and creates/updates SOs with `AssetDatabase.CreateAsset`/`AddObjectToAsset`, then `AssetDatabase.SaveAssets()`. Pros: full control, can update only changed fields (preserve hand-set references), can run from CI via `-executeMethod`.

**(d) Code generation.**
Generate the C# SO/DTO classes *and* the data from a schema, so adding a column adds a field with no hand-written code. Examples: UnityMasterData (generates DTO/DAO/VO + exporter), SchemaImporter (generates SO class + assets), Luban (generates typed classes + data). This is the strongest answer to "zero new code per content piece".

### 2.4 Concrete tools & libraries

**General config pipelines (the industrial-strength option):**
- **Luban** — "powerful, easy-to-use, elegant and stable game configuration solution." Excel/CSV/JSON/XML/YAML/Lua sources → C#/Java/Go/C++/Lua/Python/… code + binary/JSON/protobuf/msgpack/flatbuffers data. Features: nested/bean/OOP-inheritance types, **ref (ID) validation, path (asset) validation, range checks, size checks**, export groups, data tags, localization, and (5.0+) AI-native skills/MCP. This is the de-facto standard for large CN/global mobile projects.
  - Repo: https://github.com/focus-creative-games/luban
  - Excel format wiki: https://github.com/focus-creative-games/luban/wiki/excel
  - Feature list: https://github.com/focus-creative-games/luban/wiki/feature
  - Getting started: https://github.com/focus-creative-games/luban/wiki/start_up
  - Unity integration example in the docs (copy `LubanLib`, enable `unsafe`).
- **UnityMasterData** (tani-shi) — Excel as source of truth; generator emits DTO/DAO/VO + enums + exporter; writes SO assets (Addressables-friendly); CI-friendly (everything generated). Article (JP): https://qiita.com/tani-shi/items/c3841af724b354ba4d88
- **protobuf-unity** — compile `.proto` to C# in-editor; good for very large datasets. https://github.com/insthync/awesome-unity3d (listed)

**Google Sheets → Unity:**
- **potato-sheets** (MIT, OpenUPM): `[ContentAsset(ImportType.Automatic, "id")]` + `[Content(...)]` on fields; automatic import names the asset from the primary key. https://github.com/tlauterbach/potato-sheets
- **UniGame.GoogleSpreadsheetsImporter** (MIT): import/export SOs, nested tables, Addressables AssetReferences, custom data providers/co-processors; recommends Odin. https://github.com/UnioGame/UniGame.GoogleSpreadsheetsImporter
- **Bobbin** (MIT, fork of radiatoryang/bobbin): downloads public Google Sheets/Docs (or any URL) into the project; one-way, no OAuth. https://github.com/ssmasrour/Google-Sheets-to-Unity
- **Google Sheets For Unity** (paid asset) and **Easy Connect for Google Sheets** (paid; service-account auth, read/write, async). https://tmls.gitbook.io/easy-connect-gsheets-unity
- **Unity-QuickSheet** / **Unity-Excel-Importer** (classic JP tools; OAuth + generate SO from a sheet) — comparison article: https://kan-kikuchi.hatenablog.com/entry/ExcelImporter_QuickSheet
- **UnityGoogleSheet** ("UGS"): generate C# + JSON from sheets, load by namespace. (Docs: https://shlifedev.gitbook.io/unitygooglesheets )
- **SchemaImporter** (karechi-na): generates the SO class *and* the assets from a Sheet/CSV whose row 1 = field names, row 2 = types. https://qiita.com/karechi-na/items/a887f51092fdbf3de0e0
- **Scriptable Sheets** (paid): one-click Google Sheets importer + CSV/TSV/JSON import/export. https://lunawolfstudios.com/scriptable-sheets

**CSV / flat files:**
- **CSV to ScriptableObject Import** (paid, cheap): import CSV into `.asset` files based on your SO classes; configurable which fields update from CSV vs stay hand-set. https://assetstore.unity.com/packages/tools/input-management/csv-to-scriptable-object-import-283814
- **CSVSerializer** (asset, JP tutorial using it): deserialize a CSV straight into `[SerializeField]` arrays. https://hu-gsd.com/lecture/load_spreadsheets

**YAML:**
- **YAML Importer To ScriptableObject** (paid): `.yamldata` ScriptedImporter → SO sub-assets; SO→YAML export; bulk window; schema validation; generates C# classes; optional Addressables registration. https://assetstore-fallback.unity.com/packages/tools/utilities/yaml-importer-to-scriptableobject-utility-390486
- (No first-party TOML importer; use Tomlyn via NuGetForUnity and a `ScriptedImporter` on a custom extension.)

**JSON:**
- `JsonUtility` is built-in but can't do dictionaries or polymorphism; **Newtonsoft.Json** (`com.unity.nuget.newtonsoft-json`) is the common replacement and is required by several of the tools above. The Liquid Fire's "Make a CCG – JSON" is a clean worked example of JSON-backed cards. https://theliquidfire.com/2018/02/19/make-a-ccg-json/

**Runtime database (SQLite):** viable when relationships/queries dominate, but it's a *runtime* store, not an authoring pipeline; most shipped games keep authored content in SO/JSON and use SQLite only for large runtime state. Discussion: https://gamineai.com/blog/unity-scriptableobjects-json-sqlite-data-layer-ship-2026

### 2.5 Recommended shape for a new project

1. Author in **Google Sheets/Excel** with a strict schema convention (row 1 = field names, row 2 = types, then data) — the Luban/UnityMasterData/SchemaImporter convention.
2. **Bake** to SO assets (or generated C# + data) with a menu/CI tool, keyed by a stable **primary key column**.
3. **Validate** on bake (IDs unique, refs resolve, asset paths exist, ranges) and again at build (§4).
4. Keep the external table as truth; make generated output obvious and never hand-edit it.

---

## 3. ID systems & stable references

### 3.1 Why GUID references break

Unity serialises an object reference as `{fileID, guid, type}`. The GUID lives in the asset's `.meta` file.
- Cross-file reference format: https://docs.unity.com/en-us/engine/6000.7/manual/assets-and-media/assets-managing-runtime/assets-direct-reference

References break when:
- an asset is **deleted and re-added** (new `.meta` → new GUID),
- an asset is **replaced** while old identity assumptions persist,
- a **script/class/namespace/assembly** is renamed,
- assets are moved/renamed *without* their `.meta`,
- a Git merge changes identity or prefab relationships incompatibly.

Sources: https://7wolves.org/articles/why-unity-references-break-after-refactors-or-asset-replacement and https://7wolves.org/articles/why-unity-references-break-after-refactors-or-asset-replacement (semantic validation follow-up: https://7wolves.org/articles/detect-missing-scripts-broken-references-ci/ )

**Rule:** move and rename assets **with their `.meta`**; never delete+recreate a content asset; never hand-write `.asset` files (the `m_Script` GUID must match the script's `.meta`).

### 3.2 The stable-ID pattern

Give every content object a **stable string (or int) ID** that is the key across saves, patches, analytics, external tables and code, and resolve objects through a registry rather than by GUID.

Two layers:
1. **Design-time key**: the ID is authored (or derived from the primary key in the source table). It never changes even if the asset file is renamed/moved.
2. **Runtime resolution**: a `Dictionary<string, T>` built from a catalog/registry SO.

Concrete examples:
- Eshan Naithani's `ItemDefinition.itemId` + `ItemCatalog.TryGetItem(itemId, out def)` with a lazily-built `Dictionary`. https://www.eshannaithani.com/blogs/unity-game-content-pipeline
- Bronson Zgeb's **SerializableScriptableObject** stores the asset's GUID in the asset at author time so it's available at runtime, and you can load Addressables by GUID. https://bronsonzgeb.com/index.php/2021/09/11/the-scriptable-object-asset-registry-pattern/
- EasyCS `EntityPredefinedScriptableObject` serialises an entity ID so it's stable across scenes/sessions/builds. https://github.com/Watcher3056/EasyCS

### 3.3 Generated C# constant classes

Turn IDs into compile-time-checked constants so `if (itemId == "iron_sword")` becomes `if (itemId == Items.IronSword)`.
- **NeoFPS `ConstantsSettings`**: a SO that generates a constants class + a dropdown drawer; "wrapped constant that acts like an enum but converts to its base type" — explicitly for object IDs/keys without string+dictionary overhead. https://docs.neofps.com/manual/neofpsref-so-constantssettings.html
- **Unity Game Foundation** generates constants classes from data. https://docs.unity.cn/Packages/com.unity.game-foundation@0.8/manual/ConstantsGeneration.html
- **Luban** can generate typed classes; GameDevelopmentKit layers a **second codegen pass** that emits `UIFormId`, `EntityId`, `SceneId`, `SoundId` constants from exported JSON — exactly the "generated constants from data" pattern. https://github.com/XuToWei/GameDevelopmentKit/blob/main/Book/Luban配置.md
- **Odin / Tri-Inspector / NaughtyAttributes** dropdown attributes (`[ValueDropdown]`, `[Dropdown]`) reduce typo-class bugs even without codegen.

### 3.4 Lookup registries

- `ScriptableObjectDatabase` gives you a runtime query API + a selector dropdown tied to the DB. https://github.com/platinio/Unity-ScriptableObjectDatabase
- `ItemCatalog`/`ContentRegistry` pattern (above).
- Bronson Zgeb's registry: a `Dictionary<Guid, T>` built once, supporting load/save and network send. https://bronsonzgeb.com/index.php/2021/09/11/the-scriptable-object-asset-registry-pattern/
- Addressables **address** is itself a stable string key — you can address assets by a meaningful key and change the file path without breaking loads. https://dev.to/attiliohimeki/a-primer-on-unity-addressables-and-ugs-cloud-content-delivery-4n1d

### 3.5 Validate IDs

- Unique, non-empty IDs per type (build validator, §4).
- **Foreign-key/reference checks at bake time** — Luban's `ref` check validates that every referenced ID exists, including inside lists/nested beans. https://github.com/focus-creative-games/luban/wiki/excel
- Asset-path fields validated as real paths — Luban's `path=unity` check. Same wiki.

### 3.6 `GlobalObjectId` (editor-only, for tooling)

For authoring tools that need a stable handle to an object **inside a scene or asset** (where `AssetDatabase.TryGetGUIDAndLocalFileIdentifier` fails), Unity provides `GlobalObjectId`.
- Format `GlobalObjectId_V1-{i}-{a}-{l}-{p}`; stable across editor sessions and serialisation.
- **Editor-only**: cannot be used at runtime / in Play mode / in player builds; changes if the object moves to a new scene; scenes must be saved before an ID exists.
- https://docs.unity.cn/6000.7/Documentation/ScriptReference/GlobalObjectId.html
- `GlobalObjectId` is what Tri-Inspector's `[InlineEditor]` and the Tri Validator use to address assets (`tri validate_asset --global_id <id>`). https://github.com/codewriter-packages/Tri-Inspector

---

## 4. Validation & linting for content

Catch broken content at the earliest possible moment. Use a layered approach; each layer catches what the previous can't.

### Layer 1 — Inline (author-time) feedback
- **`OnValidate()`** on the SO/MonoBehaviour: called when the script loads or a value changes in the Inspector. Good for clamping, cross-field checks, warning logs. **Editor-only** in practice (Inspector-driven).
- **`ISerializationCallbackReceiver`**: `OnBeforeSerialize`/`OnAfterDeserialize` for reliable validation/normalisation independent of the Inspector.
- **PropertyDrawer validation** renders errors/warnings inline in the Inspector (red field). `[Required]`, `[Min]`, `[Range]`, `[ValidateInput]` (Odin/Tri) do this.
- Community discussion of the three hook points: https://discussions.unity.com/t/can-you-add-validation-for-custom-attributes-on-fields/1656369
- Odin Validator attribute list + example: https://odininspector.com/tutorials/odin-project-validator/getting-started-with-odin-project-validator

### Layer 2 — Import-time
- **`AssetPostprocessor`**: run checks the moment a model/texture/asset lands. Example validator flags poly counts, naming, missing LODs, texture size, normal-map suffixes. https://github.com/SaiiPrashanth/Asset_Validator
- Custom importer (`ScriptedImporter`) should **fail loudly** on bad source data (log error + not emit a broken asset).

### Layer 3 — Project-wide scan (the "Asset Validator" class of tool)
- **Odin Validator** (paid, part of Odin): scans all assets/scenes, live + global, built-in rules (missing references, missing scripts, broken prefab connections, duplicate components, invalid layer/renderer/position, invalid UnityEvents, obsolete components), custom `ValueValidator`/`AttributeValidator`/`RootObjectValidator`/`SceneValidator`/`ISelfValidator`, **bulk fix**, and automation hooks (on build / on play / on project load / from build server). https://odininspector.com/odin-validator , https://odininspector.com/tutorials/odin-project-validator/getting-started-with-odin-project-validator
- **Tri Project Validator** (free, Tri-Inspector 2.0): same validation attributes power a project-wide window; live validation, hierarchy integration, and a headless `TriValidator.ValidateProjectAsJson()` for **CI and AI agents**; exposes `unity command tri validate_project`. https://github.com/codewriter-packages/Tri-Inspector
- **Asset Validator** (paid asset): customisable validators for assets/components/fields, integrates as a unit test in CI; adds `[Required]`/`[ResourcePath]`. https://discussions.unity.com/t/released-asset-validator/935102
- **Asset_Validator** (MIT, free): import-time model/texture validation with a log window. https://github.com/SaiiPrashanth/Asset_Validator

### Layer 4 — Build gate
- **`IPreprocessBuildWithReport`**: throw `BuildFailedException` to cancel the build on content errors. Unity docs explicitly list "validation checks" and "fail the build with a clear message" as a use case, and stress deterministic build callbacks. https://docs.unity.com/en-us/engine/6000.3/script-reference/unityeditor/build/ipreprocessbuildwithreport
- Expose the *same* validator as a menu item (`Tools > Content Pipeline > Validate All Content`) and as a CI method (`-batchmode -nographics -quit -executeMethod ...` → `EditorApplication.Exit(1)` on failure). Full worked example: https://www.eshannaithani.com/blogs/unity-game-content-pipeline
- `IPostprocessBuildWithReport` for post-build reporting. https://docs.unity.com/en-us/engine/6000.3/script-reference/unityeditor/build/ipostprocessbuildwithreport
- Naming-convention build gate example (severity model: only block on `Error`): https://yoo.be/unity-asset-naming-validator-editor-script

### Layer 5 — Repository-level reference integrity (CI, no Editor)
Semantically parse `.meta` + YAML to detect dangling GUIDs/fileIDs, missing scripts, broken prefab sources, hierarchy/ownership errors — faster and Editor-free for PR checks. https://7wolves.org/articles/detect-missing-scripts-broken-references-ci/

### Practical validation checklist
- IDs: non-empty, unique per type, stable.
- References: every ID resolves; every `AssetReference` resolves; no nulls where required.
- Assets: paths exist (Luban `path=unity`), naming convention, `.meta` committed.
- Ranges: numeric bounds, list sizes (Luban `range`/`size`).
- Semantics: e.g. "a card with a Damage effect must have a numeric magnitude".
- Regression baseline: record pre-existing issues so new checks block only *new* regressions.

---

## 5. Effect/ability data modeling that scales

The goal: hundreds of distinct abilities/cards/effects, authored as data, with **no new class per effect** in the common case, and a clear extension point when you do need one.

### 5.1 The canonical decomposition

Oriol Cosp's widely-cited write-up (for *Gods vs Horrors*, a Hearthstone-Battlegrounds/Super Auto Pets-like auto-battler) reduces every ability to **four parameterised components**:
- **Trigger** — when it happens (when you play a card, when this minion dies, end of turn, after taking damage). Plus an optional **trigger condition** ("if X, then Y").
- **Effect type** — what it does (deal damage, increase stats, choose a card, get gold).
- **Effect values** — magnitudes; sometimes computed at runtime via encoded references like `num.origin.atk`, `num.hand.count`, `num.target.def`.
- **Targets** — broken into **location** (your army/hand/enemies/shop) × **position** (all/adjacent/origin/selected) × **filters** (type/cost/…).
- Plus a **modifiers** bucket for one-offs (repeat effects, permanent buffs).

A card = a list of ability IDs; each ability = a row in an Excel sheet. Adding an ability = adding a row. https://oriolcosp.com/how-to-make-a-digital-card-game

This is the same decomposition used across the industry (see GAS below). Design your schema around **Trigger × Target × Effect × Values**, and treat "Condition" and "Modifier" as optional sub-fields.

### 5.2 A concrete schema (data-first, e.g. CSV/Sheet)

```
AbilityId, Trigger, TriggerCondition, TargetLocation, TargetPosition, TargetFilter, EffectType, EffectValues, Modifiers
fireball, OnPlaySelf, , Enemies, All, , Damage, 6, 
battlecry_buff, OnPlaySelf, num.hand.count>0, Allies, All, , IncreaseStats, 1,1, 
last_stand, OnDeathSelf, , Enemies, All, , Damage, 3, repeat
```

### 5.3 A concrete schema (SO-based, composition)

The `Seekers` ability system models an ability as a **timeline of Outcomes**, each Outcome = Trigger + Targeting + `GameAction[]`:
```csharp
[CreateAssetMenu(menuName = "Definitions/Ability")]
public class AbilityDefinition : ScriptableObject {
    public float Duration;
    public float Cooldown;
    public Outcome[] Outcomes;               // the timeline
}
[System.Serializable]
public class Outcome {
    public string Id;
    public Trigger Trigger;                  // when
    public Targeting Targeting;              // who
    public GameAction[] Effects;             // what
}
// GameAction is itself a ScriptableObject subclass:
public class GameAction : ScriptableObject { public virtual void Invoke(List<Target> t) {} }
[CreateAssetMenu(menuName="Definitions/Game Action/Inflict Damage")]
public class InflictDamageAction : GameAction { public int InflictedDamage; public DamageType DamageType; }
```
Source: http://delphic.me.uk/blog/seekers_ability_system

The `DanAndDev/unity-data-driven-ability-system` repo is a clean, small, modern example with edit-mode tests:
- `AbilityDefinition` = metadata + `List<AbilityEffectBase>` (Damage/Heal/Knockback/ApplyStatus) + targeting strategy.
- `AbilityEffectBase` is the single extension point: subclass + `Apply(context)` → appears in the Create menu.
- **Design note from the author:** "Effects as ScriptableObjects, not code… you pay for this with a list of SO references on each definition, which isn't ideal to author without a custom inspector. For a bigger project I'd add one."
- https://github.com/DanAndDev/unity-data-driven-ability-system

The `DimitrisFuzi/UnityRoguelikeCardGame` uses `[SerializeReference] List<EffectData>` (polymorphic in-memory effects, not SO-per-effect) with `ICoroutineEffect` for timed effects; documented in `Docs/TECH_BREAKDOWN.md`. https://github.com/DimitrisFuzi/UnityRoguelikeCardGame/blob/main/Docs/TECH_BREAKDOWN.md

### 5.4 SO-per-effect vs `[SerializeReference]` polymorphism — pick deliberately

| | **SO per effect (referenced asset)** | **`[SerializeReference]` polymorphic class** |
|---|---|---|
| Storage | One `.asset` (or sub-asset) per effect | Inline in the host asset |
| Reuse | Shared across many abilities | Copied per host |
| Cross-reference | Yes (can be referenced/loaded) | **No** — only shared within the host object |
| Editor | Create-menu per subclass; needs custom/inline inspector | Type dropdown on each element; Unity draws subtypes |
| Migration | Rename type → `[MovedFrom]` on the class | Missing types → null (data preserved, see §7) |
| Best for | Reusable primitives, Addressables, designers picking from a library | Effects tightly bound to one definition |

Facts on `SerializeReference`: must be a `[Serializable]` **class** (not a struct/value type, not a `UnityEngine.Object`); managed references are **only shared within the host object** (assigning the same object to two hosts yields separate copies); missing types deserialise to `null` with the data preserved (`SerializationUtility.HasManagedReferencesWithMissingTypes`); by-value is more efficient, so use it only when you need polymorphism/shared-reference/null. https://docs.unity3d.com/6000.0/Documentation/ScriptReference/SerializeReference.html

### 5.5 GAS-style (Unreal Gameplay Ability System ported to Unity)

The most battle-tested model for RPG/action abilities. Key concepts: **Attributes** (Base/Current + Additive/Multiplicative/Override modifiers), **Gameplay Tags** (hierarchical boolean state), **Gameplay Effects** (Instant / Durational / Infinite, with modifiers, period, granted tags, stacking), **Abilities** (cost, cooldown, targeting, activation tags).
- `sjai013/unity-gameplay-ability-system` (the reference port; attributes, tags, GEs, ability logic): https://github.com/sjai013/unity-gameplay-ability-system
- `tatoforever/Unity-GAS` (2025 fork): https://github.com/tatoforever/Unity-GAS
- `MaiKuraki/UnityGameplayAbilitySystemSample` + `UnityStarter`: GAS + tags + Luban config + hot-update; "create a large number of skills by simply configuring Scriptable Objects." https://github.com/MaiKuraki/UnityGameplayAbilitySystemSample , https://github.com/MaiKuraki/UnityStarter
- `sajad0131/Unity-Gameplay-Ability-System`: MIT, custom editors, stacking, tags, 2D/3D. https://github.com/sajad0131/Unity-Gameplay-Ability-System
- `No78Vino/gameplay-ability-system-for-unity` (EX-GAS, requires Odin, self-described as not fully stable). https://github.com/No78Vino/gameplay-ability-system-for-unity
- `Unity3D-Projects/UnityGameplayAbilitySystem`: https://github.com/Unity3D-Projects/UnityGameplayAbilitySystem
- Background/why this is hard in Unity: https://discussions.unity.com/t/composition-based-and-data-driven-approach-to-game-design-data/915244
- Dev-log on implementing abilities with the Unity GAS port: https://medium.com/megastructurestudios/dev-log-ability-composition-implementation-in-gas-8a6295a94952

### 5.6 A ready data-driven deckbuilder reference

**Deckbuilder Core** (paid framework, but a good spec of what "complete" looks like): 13 built-in effect kinds (Damage multi-hit/X-cost/scaling, Block, Heal, Lose HP, Draw, Discard, Gain Energy, Apply Status, Exhaust, Add Card, Upgrade, Remove Debuffs, Gain Max Energy, + custom registered from code), every effect can carry a **condition** (target has status, HP below %, previous hit killed, enemy intends to attack, chance…), statuses with stacking/decay/triggers built from data, enemies with intent move patterns, relics with triggers, plus a **Card inspector with live preview**, an **Effect drawer that shows only the fields an effect uses**, a **Card Library window**, a **content Validator** and a **Balance Simulator**. https://rasterloom.itch.io/deckbuilder-core , https://www.fab.com/listings/b10408e5-8b75-454f-a68f-d4b500b8b8fa

Also: `AbilityGraph` — abilities described in **CSV**, validated (IDs, edges, connectivity), compiled to **protobuf** assets, loaded via **Addressables**. https://github.com/hkirishchyan/AbilityGraph

### 5.7 Design guidance
- Model **one interpreter per effect kind**, not one class per concrete ability.
- Keep the extension point narrow: a single abstract base (`AbilityEffectBase` / `GameAction`) with one `Apply`/`Invoke` method.
- Separate **data** (SO definitions, read-only) from **runtime state** (cooldowns, current HP, status instances) — never mutate the asset.
- Support **runtime-computed values** (references to source/target/hand) — this is where naive schemas break.
- Add a **custom inspector/effect drawer** early; the author of the small ability repo explicitly flags the lack of one as the main weakness at scale.
- If designers need to author *rules* (not just pick from a fixed effect list), upgrade targeting/conditions to a `[SerializeReference]` strategy or a small expression evaluator.

---

## 6. Editor UX for content creators

### 6.1 The fundamentals (no package needed)
- **`CustomEditor` / `Editor`**: per-type Inspector.
- **`PropertyDrawer`**: per-field/serializable-class rendering. `CreatePropertyGUI` (UI Toolkit) or `OnGUI` (IMGUI).
- **`ReorderableList`** (`UnityEditorInternal`): drag-reorder, add/remove, per-element callbacks. The classic pattern combines a `CustomEditor` + `ReorderableList` + a `PropertyDrawer` for the element type. https://labs.gree.jp/blog/2015/09/14299
- **Unity 6**: `PropertyAttribute.applyToCollection` lets a `PropertyDrawer` apply to the whole list/array (previously impossible). https://docs.unity3d.com/cn/6000.0/ScriptReference/PropertyDrawer.html
- Gotcha: `PropertyField` can't render an `objectReferenceValue`'s contents; construct a `SerializedObject` for the nested SO (`new SerializedObject(element.objectReferenceValue)`) — see the card-game editor answer. https://stackoverflow.com/questions/62768791/

### 6.2 Attribute libraries (declarative UX)
| Library | Cost | Strength | Limit |
|---|---|---|---|
| **Odin Inspector + Serializer** | Paid (~$55/seat) | 100+ attributes, custom serializer (dictionaries, polymorphism, generics), editor windows, **Odin Validator**, Visual Designer | Paid; ships a runtime serializer dependency |
| **Tri-Inspector** | Free (MIT) | Most Odin-like: `[Button]`, groups/tabs, `[Required]` with fix action, `[ValidateInput]`, `[TableList]`, `[InlineEditor]`, dropdowns (`[Scene]`,`[Layer]`,`[AnimatorParameter]`), **Tri Project Validator** (CI/agents) | No custom serializer (no dict serialization pre-Unity-6.6) |
| **NaughtyAttributes** | Free (MIT) | `[Button]`, `[Dropdown]`, `[AnimatorParam]`, `[InputAxis]`, `[Layer]`, `[MinValue]`, `[ShowIf]`, `[ReorderableList]` | Unmaintained; no serializer; some attributes don't work in custom editors unless you inherit `NaughtyInspector` |
| **SaintsField** | Free | PropertyDrawer/DecoratorDrawer based, wide attribute range, composable | No serializer |
| **Editor Toolbox** (ChasingImagines) | Free (MIT) | `[Find]` type-safe picker, `[Inline]` in-place SO editor, `[ReadOnlyField]` | Smaller ecosystem |

Sources: https://wallstop.github.io/unity-tips/odin , https://github.com/codewriter-packages/Tri-Inspector , https://github.com/dbrizov/NaughtyAttributes , https://github.com/ChasingImagines/EditorToolbox , https://wollerlab.com/unity/odin-inspector

Recommendation: **start with Tri-Inspector (free) for attributes + validation**, add **Odin** if you need dictionary/polymorphic serialization, visual editor windows, or bulk-fix validation. Avoid NaughtyAttributes for new projects unless you specifically need its small surface.

### 6.3 Inline sub-asset editing
- **Tri-Inspector `[InlineEditor]`**: embed a referenced asset's full editor (modes: GUIOnly / Header / Preview / GUIAndPreview / FullEditor). Note performance: each inline editor instantiates an extra `Editor`; use foldouts. https://deepwiki.com/codewriter-packages/Tri-Inspector/3.3-inline-editors
- **Odin `[InlineEditor]`** + community `[NestedScriptableObjectField]`/`[NestedScriptableObjectList]` attributes that create nested SOs as sub-assets from a dropdown. https://odininspector.com/community-tools/59D/nested-scriptable-object-attributes-(field-and-list)
- **InspectInline**: `[InspectInline(canEditRemoteTarget = true, canCreateSubasset = true)]`. https://github.com/garettbass/UnityExtensions.InspectInline
- **Editor Toolbox `[Inline]`**: `[Inline(startExpanded, MaxDepth=4)]` with cycle detection. https://github.com/ChasingImagines/EditorToolbox
- **scriptableobject-propertydrawer**: create/edit sub-assets from a button. https://github.com/felipemcoliveira/scriptableobject-propertydrawer

### 6.4 "One screen per content type" authoring windows
The highest-leverage tool for content scale: a dedicated EditorWindow that shows **many assets at once** as rows, with bulk edit, search and validation.
- **Scriptable Sheets** (paid): one row per asset, columns per field, sort/filter, copy-paste, Google Sheets, sub-assets, Addressables, `SerializeReference`; no code. https://lunawolfstudios.com/scriptable-sheets
- **ScriptableObject Browser** (free): 3-column browse/search/create/edit by type. https://github.com/huchi57/ScriptableObjectBrowser
- **ScriptableObjectDatabase** (free): dedicated DB window + dropdown selector. https://github.com/platinio/Unity-ScriptableObjectDatabase
- **DataForge LITE** (free): spreadsheet-style editing of SOs. (listed: https://github.com/insthync/awesome-unity3d)
- **Deckbuilder Core**: Card Library window + Effect drawer + Validator + Balance Simulator. https://rasterloom.itch.io/deckbuilder-core
- **Boss Room** ships an Editor tool that enforces starting from the Startup scene — a small example of a project-specific workflow guard. https://docs-multiplayer.unity3d.com/netcode/1.3.0/learn/bossroom/bossroom-architecture

### 6.5 A minimal "content authoring window" recipe
1. `EditorWindow` with a type selector (`AssetDatabase.FindAssets("t:MyDefinition")`).
2. Render a `ReorderableList`/UI Toolkit `ListView` of instances; each row = a compact summary + inline fields.
3. Add buttons: **Create**, **Duplicate**, **Validate**, **Rebuild Registry**, **Bake from source**.
4. Use attributes (`[Required]`, `[Min]`, `[ValueDropdown]`) on the SO class so the same rules apply in the normal Inspector.
5. Use `EditorUtility.SetDirty` + `AssetDatabase.SaveAssets`; wrap edits in `Undo.RecordObject`.

---

## 7. Migration & versioning of content data

### 7.1 Field renames — `[FormerlySerializedAs]`
Unity serialises fields **by name**. Renaming a field silently loses its value unless you add:
```csharp
using UnityEngine.Serialization;
[FormerlySerializedAs("hitpoints")] public int health;
```
- Editor-only attribute; `AllowMultiple = true` (so you can chain several old names).
- It is a **rename mapping, not a type conversion**; keep the type compatible.
- Must be added **before** you rename (after the data has already been saved as default it's too late).
- Docs: https://docs.unity.com/en-us/engine/7000.0/script-reference/unityengine/serialization/formerlyserializedasattribute
- Unity serialization best-practices (stale data, why Unity preserves it): https://docs.unity.com/en-us/engine/6000.7/manual/programming-environment/code-reload-serialization/script-serialization/best-practices

### 7.2 Type/namespace/assembly renames — `[MovedFrom]`
For **renamed classes** (especially `[SerializeReference]` and polymorphic types):
```csharp
using UnityEngine.Scripting.APIUpdating;
[MovedFrom(false,
    sourceNamespace: "Game.Characters",
    sourceAssembly: "Assembly-CSharp",   // old assembly name, without .dll
    sourceClassName: "BurstMove")]
public class DashAbility : Ability { ... }
```
- Put `[MovedFrom]` on the **new** type; also add `[FormerlySerializedAs]` to any renamed fields in the same change.
- For nested classes: `[MovedFrom(true, sourceClassName: "ParentClass/RenamedClass")]`.
- For `[SerializeReference]` collections, all affected (base and derived) classes may need the attribute for collections to re-resolve.
- Caveat: `MovedFrom` has `AllowMultiple = false`, so **you cannot stack it across two renames**; plan accordingly (stable IDs avoid this).
- Sources: https://opsive.com/support/documentation/ultimate-character-controller/programming-concepts/refactoring/ , https://discussions.unity.com/t/formerlyserializedasattribute-for-serializereference/878027 , https://discussions.unity.com/t/serializereference-data-loss-when-class-name-is-changed/756470

### 7.3 Structural change — explicit schema version + migration runner
For changes `[FormerlySerializedAs]`/`[MovedFrom]` can't express (split/merge fields, change representation, change meaning), use an explicit version and a migration pass:
1. Add `public int schemaVersion;` to the content type.
2. Write an editor migration that iterates all assets of the type and upgrades `version → current`, using `SerializedObject`/`SerializedProperty` (safer than direct field writes), with **Undo snapshots** and `EditorUtility.SetDirty` + `SaveAssets`.
3. Keep the **old serialized field present** until the data has been copied (removing it first loses the data).
4. Run in dry-run/preview first.
- A reusable, dependency-free **ScriptableObject migration template** (collect → prepare → apply → report; dry-run; handles sub-assets; counts scanned/matched/changed/failed): https://gist.github.com/ShortKedr/4d3a0b001ea5fa885f4e901629d82812
- Practitioner approach: add the old member under a new name, copy data with an editor script, then remove the old one. https://discussions.unity.com/t/migrating-scriptable-objects/838338
- A production audit/coverage/cleanup tool for serialized field renames (paid, but a good spec of the workflow: audit mappings → coverage scan → reserialize → cleanup proof → CI gates): https://bjorv.com/articles/unity-serialization-migration-guard/safely-rename-serialized-fields-in-unity

### 7.4 Unity's roadmap
Unity has a **roadmap item for built-in C# serialized data migration** covering field type changes, split/merge, meaning changes, refactors and Object type changes — beyond today's rename-only `[FormerlySerializedAs]`. As of this writing it is a roadmap/feedback item, not shipped. https://unity.com/cn/roadmap/578-c-serialized-data-migration

### 7.5 Content versioning vs save versioning
Keep these separate:
- **Content data** (definitions) is versioned by `schemaVersion` + migration in the editor.
- **Player save data** is versioned separately, with golden-fixture saves from every shipped build tested in CI, atomic write (backup → temp → rename), and a step migrator on the JSON DOM. https://toanlb.dev/en/posts/game-save-schema-migration-unity
- Stable IDs are what let saves/patches survive content churn (§3).

### 7.6 Habits that minimise migration pain
- Always add `[FormerlySerializedAs]` when renaming a serialized field; treat it like a DB migration.
- Prefer **stable IDs** over GUID/name-based identity.
- Keep runtime state out of assets (so migration only touches definitions).
- Keep old serialized fields until migration is proven; never delete+recreate an asset (GUID change).
- Save one asset/save per version as a **golden fixture** and test upgrades in CI.

---

## 8. Case studies / open-source repos worth studying

| Repo / project | URL | Why it's worth reading |
|---|---|---|
| **UnityTechnologies/PaddleGameSO** | https://github.com/UnityTechnologies/PaddleGameSO | First-party companion to the SO e-book; clean patterns: data containers, delegate objects, event channels, enums-as-SOs, runtime sets |
| **roboryantron/Unite2017** | https://github.com/roboryantron/Unite2017 | The canonical "Game Architecture with Scriptable Objects" sample (variables, events, runtime sets) |
| **Unity-Technologies/com.unity.multiplayer.samples.coop (Boss Room)** | https://github.com/Unity-Technologies/com.unity.multiplayer.samples.coop | Production-grade sample; game data in SOs organised by enum, exposed via `GameDataSource`; `ActionDescription`/`CharacterData` are "substantially data driven"; architecture doc explains assembly split |
| **unitytechnologies/open-project-1 (Chop Chop)** | https://github.com/unitytechnologies/open-project-1 | Open-source demo built on SO **event channels**; wiki documents every system. (Archived Dec 2021 but a good reference.) |
| **focus-creative-games/luban** | https://github.com/focus-creative-games/luban | The reference external-table→code+data pipeline: ref/path/range validation, export groups, OOP types, multi-format output, localization |
| **MaiKuraki/UnityStarter** | https://github.com/MaiKuraki/UnityStarter | "Production-ready modular framework": UE-style GAS, **Luban config pipeline**, generated tags, DI, CI. A full end-to-end content pipeline in one repo |
| **sjai013/unity-gameplay-ability-system** | https://github.com/sjai013/unity-gameplay-ability-system | The most-referenced Unity GAS port; attributes/tags/effects/abilities as SOs |
| **DanAndDev/unity-data-driven-ability-system** | https://github.com/DanAndDev/unity-data-driven-ability-system | Small, clean, honest: composition over inheritance, data over code, edit-mode tests, and a candid note about the missing custom inspector |
| **DimitrisFuzi/UnityRoguelikeCardGame** | https://github.com/DimitrisFuzi/UnityRoguelikeCardGame | Documented deckbuilder with `[SerializeReference]` polymorphic effects, `ICoroutineEffect`, enemy intent; `Docs/TECH_BREAKDOWN.md` |
| **hkirishchyan/AbilityGraph** | https://github.com/hkirishchyan/AbilityGraph | CSV → validated graph → protobuf → Addressables; shows a "compile content" pipeline |
| **sigtrapgames/SmartData** | https://github.com/sigtrapgames/smartdata | Designer-friendly, editor-driven data/event framework based on the Unite 2017 talk; code-gen templates, visual debugger graph |
| **DanielEverland/ScriptableObject-Architecture** | https://github.com/DanielEverland/ScriptableObject-Architecture | Popular SO architecture library (event listeners, variables); good reference for the event-channel pattern |
| **SolidAlloy/GenericScriptableArchitecture** | https://github.com/SolidAlloy/GenericScriptableArchitecture | Small, generic SO variables/events; clamped types |
| **unity-atoms** | https://github.com/insthync/awesome-unity3d (listed) | Modular SO-based architecture, widely used |
| **mob-sakai/SubAssetEditor** | https://github.com/mob-sakai/SubAssetEditor | Sub-asset management reference |
| **garettbass/UnityExtensions.InspectInline** | https://github.com/garettbass/UnityExtensions.InspectInline | Inline editing + sub-asset embedding reference |
| **codewriter-packages/Tri-Inspector** | https://github.com/codewriter-packages/Tri-Inspector | Free inspector attribute library + project validator; source is a good extension-model reference |
| **dbrizov/NaughtyAttributes** | https://github.com/dbrizov/NaughtyAttributes | Widely used attribute library; clear README on the attribute-vs-custom-editor trade |
| **YarnSpinnerTool/YarnSpinner** | https://github.com/YarnSpinnerTool/YarnSpinner | Dialogue as a compiled script language with a runner/presenter split — the model for narrative content |
| **tani-shi/unity-master-data (UnityMasterData)** | https://github.com/tani-shi/unity-master-data | Excel-as-truth → generated DTO/DAO/VO + SO assets; CI-friendly |
| **AmanThuL/shenicest-2026 guidelines** | https://github.com/AmanThuL/shenicest-2026/blob/main/docs/guidelines/02-project-structure.md | A concrete, opinionated project-structure + naming guideline for SO data assets |
| **insthync/awesome-unity3d** & **StefanoCecere/awesome-opensource-unity** | https://github.com/insthync/awesome-unity3d , https://github.com/StefanoCecere/awesome-opensource-unity | Curated lists (ScriptableObject category) to find more tools |

---

## 9. Practical tooling checklist for a new project

**Goal:** designers author lots of varied content with minimal or zero new code per piece.

### A. Foundations (do in week 1)
- [ ] Write a **style guide**: folder structure, naming (PascalCase, no spaces), where classes vs instances live, one class per file.
- [ ] Decide **source of truth per domain** (SO-native vs external table) and write it down.
- [ ] Choose a **stable-ID scheme** (`string` primary key, ideally generated from the source table) for every content type. Add an `id` field to every definition SO.
- [ ] Add `[CreateAssetMenu]` to every definition type and a `Data/<Type>/` folder convention.

### B. Ingestion (if external tables)
- [ ] Adopt a **table schema convention** (row 1 = field names, row 2 = types, then data) — the Luban/SchemaImporter convention.
- [ ] Choose the pipeline: **Luban** (large/complex/validated), **UnityMasterData** (Excel + generated code), a **Google Sheets importer** (potato-sheets / UniGame / Bobbin / ScriptableSheets), or a **custom `ScriptedImporter`** (CSV/JSON/YAML).
- [ ] Make the bake **idempotent**, keyed by primary key, and **only update intended fields** (preserve hand-set asset references if designers also work in Unity).
- [ ] Mark generated output clearly (`Generated/` folder, header, `sourceHash`); forbid hand edits.
- [ ] Register import **dependencies** (`DependsOnArtifact`) and keep importers **deterministic**.
- [ ] Provide a **menu item + CI `-executeMethod`** to run the bake.

### C. References & lookup
- [ ] Store cross-content references as **IDs**, not GUID references, in anything that survives reimport/save/patch.
- [ ] Build a **registry/catalog** SO + `Dictionary` lookup; rebuild it from a menu/CI command.
- [ ] Generate a **C# constants class** from the ID set; use it in code and dropdowns.
- [ ] Use `AssetReference`/`AssetReferenceT<T>` (Addressables) for heavy assets; load on demand, release when done.
- [ ] Keep Addressables groups aligned to **load/unload together**; use labels for growing content.

### D. Authoring UX
- [ ] Add a free attribute library (**Tri-Inspector**; add **NaughtyAttributes**/SaintsField if wanted) for `[Button]`, `[Required]`, groups, dropdowns, `[ValidateInput]`.
- [ ] Add **inline sub-asset editing** (`[InlineEditor]`) for nested definitions.
- [ ] Build (or buy) a **"one screen per content type" window**: table/list of assets, bulk edit, search, create/duplicate.
- [ ] For effect data, build a **custom effect drawer/inspector** that shows only the fields each effect kind uses.
- [ ] Add a live **preview** (card text, ability summary) where feasible.

### E. Validation
- [ ] Inline: `OnValidate` + attributes (`[Required]`, `[Min]`, `[Range]`, `[ValidateInput]`).
- [ ] Import-time: `AssetPostprocessor` / importer validation (naming, sizes, required fields).
- [ ] Project-wide: a validator (Odin Validator / Tri Project Validator / custom) with rules for **unique IDs, resolvable references, non-null required fields, asset paths exist, numeric ranges**.
- [ ] Build gate: `IPreprocessBuildWithReport` that throws `BuildFailedException` on errors; expose the same checks as a menu item and a CI method.
- [ ] CI: run content validation + repository-level reference integrity (GUID/fileID) on PRs; baseline existing debt so only **new** regressions block.
- [ ] Bake-time: ID uniqueness + foreign-key (`ref`) checks + asset-path (`path`) checks.

### F. Migration & versioning
- [ ] Add `public int schemaVersion;` to content types; write a **preview → apply** migration runner (Undo + dirty + save; keep old fields until copied).
- [ ] Make `[FormerlySerializedAs]` (fields) and `[MovedFrom]` (types) a **team rule** for every rename.
- [ ] Keep runtime state **out of assets**.
- [ ] Keep **golden-fixture** saves/assets per version; test upgrades in CI.
- [ ] Never delete+recreate content assets (GUID change); always move with `.meta`.

### G. Tooling purchases worth considering
- [ ] **Odin Inspector + Odin Validator** if you want dictionary/polymorphic serialization, visual editor windows, and bulk-fix validation.
- [ ] **Scriptable Sheets** if you want a spreadsheet UI over SOs without building one.
- [ ] **Luban** (free, open source) if you have a large/complex config table set and want codegen + validation + multi-format output.
- [ ] **Asset Validator** (paid) or **Tri Project Validator** (free) for CI-integrated project validation.

---

## Appendix — quick URL index

**Unity first-party**
- SO e-book/blog: https://unity.com/blog/engine-platform/6-ways-scriptableobjects-can-benefit-your-team-and-your-code
- SO architecture how-to: https://unity.com/how-to/architect-game-code-scriptable-objects
- Runtime sets: https://unity.com/how-to/scriptableobject-based-runtime-set
- Scene workflow with SOs: https://unity.com/blog/engine-platform/achieve-better-scene-workflow-with-scriptableobjects
- ScriptableObject manual: https://docs.unity3d.com/Manual/class-ScriptableObject.html
- ScriptedImporter manual: https://docs.unity.com/en-us/engine/7000.0/manual/assets-and-media/import-assets/scripted-importers
- ScriptedImporter API: https://docs.unity.com/en-us/engine/7000.0/script-reference/unityeditor/assetimporters/scriptedimporter
- Asset Database workflow (sub-assets): https://docs.unity.com/en-us/engine/7000.0/manual/assets-and-media/asset-database/customizing-workflow
- IPreprocessBuildWithReport: https://docs.unity.com/en-us/engine/6000.3/script-reference/unityeditor/build/ipreprocessbuildwithreport
- FormerlySerializedAs: https://docs.unity.com/en-us/engine/7000.0/script-reference/unityengine/serialization/formerlyserializedasattribute
- SerializeReference: https://docs.unity3d.com/6000.0/Documentation/ScriptReference/SerializeReference.html
- GlobalObjectId: https://docs.unity.cn/6000.7/Documentation/ScriptReference/GlobalObjectId.html
- Direct asset references (GUID/fileID): https://docs.unity.com/en-us/engine/6000.7/manual/assets-and-media/assets-managing-runtime/assets-direct-reference
- Serialization best practices (stale data): https://docs.unity.com/en-us/engine/6000.7/manual/programming-environment/code-reload-serialization/script-serialization/best-practices
- Addressables planning: https://unity.com/blog/engine-platform/addressables-planning-and-best-practices
- Organizing your project: https://unity.com/how-to/organizing-your-project
- Why folder structures matter: https://unity.com/blog/engine-platform/why-folder-structures-matter
- Serialized data migration roadmap: https://unity.com/cn/roadmap/578-c-serialized-data-migration
- Unity Production Pipeline (beta): https://docs.unity.com/en-us/unity-production-pipeline/overview

**Practitioner articles**
- Oriol Cosp, "How to make a digital card game": https://oriolcosp.com/how-to-make-a-digital-card-game
- Seekers ability system: http://delphic.me.uk/blog/seekers_ability_system
- Eshan Naithani content pipeline: https://www.eshannaithani.com/blogs/unity-game-content-pipeline
- Bronson Zgeb asset registry: https://bronsonzgeb.com/index.php/2021/09/11/the-scriptable-object-asset-registry-pattern/
- Eyas, "All the places a ScriptableObject is stored": https://blog.eyas.sh/2020/09/where-scriptableobjects-live/
- 7 Wolves, "Why Unity references break": https://7wolves.org/articles/why-unity-references-break-after-refactors-or-asset-replacement
- 7 Wolves, "Detect missing scripts in CI": https://7wolves.org/articles/detect-missing-scripts-broken-references-ci/
- Opsive refactoring (MovedFrom/FormerlySerializedAs): https://opsive.com/support/documentation/ultimate-character-controller/programming-concepts/refactoring/
- Save schema migration: https://toanlb.dev/en/posts/game-save-schema-migration-unity
- gamineai, SO vs JSON vs SQLite: https://gamineai.com/blog/unity-scriptableobjects-json-sqlite-data-layer-ship-2026
