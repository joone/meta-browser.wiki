## Web Benchmark
* https://web.basemark.com/
* https://www.wirple.com/bmark/
* https://browserbench.org/MotionMark/

## WebGL Test 
* https://threejs.org/examples/#webgl_interactive_instances_gpu
* https://threejs.org/examples/#misc_lights_test
* https://threejs.org/examples/#webgl_postprocessing_ssaa_unbiased
* https://webglsamples.org/aquarium/aquarium.html (5000 fishes)
* http://www.fishgl.com/ (400 fishes)

## Canvas Test
* http://www.kevs3d.co.uk/dev/canvasmark/
* http://www.smashcat.org/av/canvas_test/

## zero-copy textur upload
* http://browsertests.herokuapp.com/perf/background_color_animation.html
* https://codepen.io/cubix4u/pen/KXpKRe

## 4K video
* https://vimeo.com/155404383 (H.264 4k)
* https://vimeo.com/116132006 (H.264 4k 60fps)
* https://www.youtube.com/watch?v=pMxgov6_5TA (vp9 4k)
* https://www.youtube.com/watch?v=mkggXE5e2yk (vp9 4k 60fps)
* https://www.youtube.com/watch?v=7Vk3qJ4LwAw (vp9 4k 60fps)
* https://www.youtube.com/watch?v=1La4QzGeaaQ&t=218s (vp9 8K 60fps)

```
$ out/Release/content_shell --ozone-platform=gbm --enable-accelerated-video  --show-fps-counter  --no-sandbox
```

## Tips
If you add the runtime parameter below, Chromium overlays an FPS meter at the top right of the browser window which updates in real-time.
```
--show-fps-counter 
```
However, it is difficult to calculate the average of FPS. In this case, add the below parameters, you will see the change of FPS in your terminal. Copy more than 50 values and calculate the average.
```
 --enable-logging=stderr --v=2
```