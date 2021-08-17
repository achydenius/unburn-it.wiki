# TODO:
- [x] add initial audio loops & cross fading
- [x] initial movement: rotate horizontally by dragging mouse
- [x] play button interaction: hover and click with sound
- [ ] move the fish around
- [ ] transition from intro to main scene
- [ ] move some of the objects up and down with water (?)
- [ ] add small amount of shading to the scene (?)
- [ ] custom loader instead of Babylon.js default
- [ ] easing at the end of main part
- [ ] try out underwater shader

# Infrastructure/technical TODO:
- [x] TypeScript
- [x] CDK for setting up infrastructure
- [x] deployment pipeline (CDK)
- [x] separate dev & prod deployments (dev.unburn.it & unburn.it)
- [ ] favicon
- [ ] social sharing metadata etc. (also for placeholder page)
- [x] replace Howler with Babylon.js audio
- [ ] split JS code at least into loader (small) and main (the large one) bundles
- [ ] optimize .glb size (most likely textures)
- [ ] simple analytics (or is AWS enough?)
- [ ] support older browsers via Babel (especially Promises/async/await)
- [ ] redirect www.unburn.it to unburn.it (?)
- [ ] remove wiping S3 production at some point (?)
- [ ] PEP or similar(?): https://doc.babylonjs.com/start/chap1/first_app
- [ ] WebM instead of mp3 (?)
- [ ] verify that interaction works with mobile (esp. pinch, etc.)
- [ ] can B.js events/actions be used to clean up stuff?
