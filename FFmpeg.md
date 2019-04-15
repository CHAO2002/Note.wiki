# [FFmpeg](https://ffmpeg.org/ffmpeg.html)

## Synopsis
```
ffmpeg [global_options] {[input_file_options] -i input_url} ... {[output_file_options] output_url} ...
```

## Main options

* -f fmt (input/output)
Force input or output file format. The format is normally auto detected for input files and guessed from the file extension for output files, so this option is not needed in most cases.

* -i url (input)
input file url

* -y (global)
Overwrite output files without asking.

* -n (global)
Do not overwrite output files, and exit immediately if a specified output file already exists.

* -c[:stream_specifier] codec (input/output,per-stream)
* -codec[:stream_specifier] codec (input/output,per-stream)
Select an encoder (when used before an output file) or a decoder (when used before an input file) for one or more streams. codec is the name of a decoder/encoder or a special value copy (output only) to indicate that the stream is not to be re-encoded.

* -stats (global)
Print encoding progress/statistics. It is on by default, to explicitly disable it you need to specify -nostats.

* -vframes number (output)
Set the number of video frames to output. This is an obsolete alias for -frames:v, which you should use instead.

* -vcodec codec (output)
Set the video codec. This is an alias for -codec:v.

## Constant Rate Factor (CRF)

This method allows the encoder to attempt to achieve a certain output quality for the whole file when output file size is of less importance. This provides maximum compression efficiency with a single pass. By adjusting the so-called quantizer for each frame, it gets the bitrate it needs to keep the requested quality level. The downside is that you can't tell it to get a specific filesize or not go over a specific size or bitrate, which means that this method is not recommended for encoding videos for streaming.

* Choose a CRF value

The range of the CRF scale is 0–51, where 0 is lossless, 23 is the default, and 51 is worst quality possible. A lower value generally leads to higher quality, and a subjectively sane range is 17–28. Consider 17 or 18 to be visually lossless or nearly so; it should look the same or nearly the same as the input but it isn't technically lossless.

Choose the highest CRF value that still provides an acceptable quality. If the output looks good, then try a higher value. If it looks bad, choose a lower value.

* Choose a preset

A preset is a collection of options that will provide a certain encoding speed to compression ratio. A slower preset will provide better compression (compression is quality per filesize). This means that, for example, if you target a certain file size or constant bit rate, you will achieve better quality with a slower preset. Similarly, for constant quality encoding, you will simply save bitrate by choosing a slower preset.

Use the slowest preset that you have patience for. The available presets in descending order of speed are:
ultrafast
superfast
veryfast
faster
fast
medium – default preset
slow
slower
veryslow
placebo – ignore this as it is not useful (see FAQ)
You can see a list of current presets with -preset help.

* Profile

Another optional setting is -profile:v which will limit the output to a specific H.264 profile. Omit this unless your target device only supports a certain profile (see Compatibility). Current profiles include: baseline, main, high, high10, high422, high444. Note that usage of -profile:v is incompatible with lossless encoding.


# Reference
* [FFmpeg](https://ffmpeg.org/ffmpeg.html)
* [Encode/H.264](https://trac.ffmpeg.org/wiki/Encode/H.264)
* [Mobile01 - CH introduction](https://www.mobile01.com/topicdetail.php?f=510&t=4500233)