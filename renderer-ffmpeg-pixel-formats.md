agg ([current](https://github.com/corrscope/corrscope/blob/8a4b55d593168ca1f32a216e78bb813484e3a364/corrscope/renderer.py#L875-L883)):

-   bytes_per_pixel = 4
-   ffmpeg_pixel_format = "rgb0"
    -   unsure what format to use to enable transparency. maybe rgba?

mplcairo (i lost the branch):

-   ~~bytes_per_pixel = 3~~
-   ~~ffmpeg_pixel_format = "rgb24"~~
-   bytes_per_pixel = 4
-   ffmpeg_pixel_format = "rgb32"
    -   # https://github.com/anntzer/mplcairo/issues/12#issuecomment-451035973
    -   # Cairo outputs bgrA.
    -   # ffmpeg bgr0 and rgb32 are equivalent, but rgb32 uses less CPU in ffplay.