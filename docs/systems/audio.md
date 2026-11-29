# Audio

One audio service, owned by `RootScope`, holding a pool of `AudioSource`s. Sound is decoupled from the objects that trigger it.

## Why a service

If an `AudioSource` lives on the object that plays a sound, the sound dies when the object is destroyed — a death sting, an explosion, or a pickup sound gets cut off in the same frame the object is removed.

A service that owns the sources fixes this: the sound keeps playing after its emitter is gone, and you get pooling and control for free.

```csharp
public sealed class AudioService
{
    private readonly List<AudioSource> _pool = new();
    private readonly AudioSource _music;

    public void PlaySfx(AudioClip clip, float volume = 1f)
    {
        var src = GetFreeSource();
        src.clip = clip;
        src.volume = volume;
        src.Play();
    }

    public void PlayMusic(AudioClip clip) { _music.clip = clip; _music.loop = true; _music.Play(); }
    public void StopMusic() => _music.Stop();
}
```

The pool lives on a persistent GameObject (the services object), never destroyed.

## Calling it

Simple, common case — hold the reference:

```csharp
public sealed class Enemy : SceneActor
{
    [SerializeField] private AudioClip _deathClip;
    private AudioService _audio;

    protected override void OnActorInitialized(RootScope root, SceneRoot scene)
        => _audio = root.Audio;

    private void Die()
    {
        _audio.PlaySfx(_deathClip);   // outlives this object
        Destroy(gameObject);
    }
}
```

Decoupled case — raise a local event and let an audio listener play it. Use this when many systems trigger sounds and you do not want them all holding the service.

## 2D vs 3D

- **2D / non-spatial:** leave `spatialBlend = 0`. Simplest; most games that do not need positional audio use this.
- **3D / spatial:** set `spatialBlend = 1` and configure rolloff on the pooled sources. Positional sounds need the source moved to the emitter position at play time.

The service can expose both `PlaySfx(clip)` and `PlaySfxAt(clip, position)`.

## Pooling

- Keep a fixed pool; reuse a free source, or steal the oldest.
- A source is free when `!isPlaying`.
- For rapid-fire sounds, either grow the pool or use `PlayOneShot` on a shared source.

## Music and buses

- Keep music on its own dedicated `AudioSource` (it should not be stolen by the pool).
- If you need per-category volume (music / SFX / UI), route through Unity's **AudioMixer** groups and expose volume setters on the service. The mixer handles the DSP; the service just sets group volume.

## Anti-patterns

- **`AudioSource` on every emitter** — sounds cut off on destroy.
- **`AudioSource.PlayClipAtPoint`** — spawns a throwaway GameObject per sound (allocation, no pooling, no control).
- **A static audio singleton** — inject the service instead.
- **Playing music through the SFX pool** — it gets stolen; give music its own source.
