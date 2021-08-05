### Description
The Audio Cue tool is a simple way to create a collection of AudioClips with variance, inspired by Unreal Engine's Audio Cue.

### Usage
```cs
[SerializeField]
private AudioCue cue;
private AudioSource _source;

private void PlayAudioCue()
{
   _source.Clip = cue.GetClip();
   _source.Pitch = cue.GetPitch();

   _source.Play();
}

private void AlternatePlayAudioCue()
{
   var clipPitchTuple = GetClipWithPitch();

   _source.Clip = clipPitchTuple.Clip;
   _source.Pitch = clipPitchTuple.Pitch;

   _source.Play();
}
```

`AudioCue.GetClip` return a randomly picked AudioClip from the Clips array. `AudioCue.GetPitch` returns the `Base Pitch` with a deviation of up to the `Pitch Deviation`.

You can use `AudioCue.GetClip` and `AudioCue.GetPitch` to get a random clip and pitch separately. You can also use `AudioCue.GetClipWithPitch` to get a tuple `(AudioClip Clip, float Pitch)` which contains the randomized clip and pitch.

### Showcase
![Showcase Image](https://i.imgur.com/nG9aspf.png)