# About

Small experiment with processing raw panorama video to stitched video using streams.

Note: commands and gists used here might not work with the current or future versions of gear360pano script(s).

# How

    ffmpeg-decode-to-stream | stitch-this-image | ffmpeg-encode-from-stream

There's a possibility to tell ```ffmpeg``` to output frames to stdout. The problem being is that the next process in the stream needs to either tell when an image begins and ends or know exactly the image length. The latter approach is easier as we can use already existing tools to slice the stream into equal parts. The former approach would require writing a specialised software.

