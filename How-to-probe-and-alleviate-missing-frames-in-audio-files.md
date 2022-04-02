This post summarizes the solution that I came up with for a question on Stack Exchange

# Problem

When a recording device (or a chain of devices) is overwhelmed, recorded samples get dropped. For some audio containers, whereabouts of the missing samples are lost. But some formats such as matroska (.mka) can retain the frames’ recording timestamps. This is great for synchronizing multiple streams, but it can cause major headaches processing the data with FFmpeg.

# Analysis

Use ffprobe to extract the frame pts

```
from ffmpegio import probe 

pts = probe.frames((‘pts’,), )


```

# Correction

## Re-timestamping (drop missing frames)

## Fill the missing samples with zeros

## Space out the nearby existing samples to fill the missing samples

