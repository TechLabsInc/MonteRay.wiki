## Constructor

### MonteRay.PathtracingRenderer( options : `Object` )

options - (optional) An object with properties to initialize the renderer.

 - **advancedLighting** : `Boolean`

    Whether to use exact lighting and enable caustics. This option slows down the rendering process, so do not enable unless you need to. Default is **false**.

 - **alpha** : `Boolean`

    Whether to enable transparency in the image. Default is **false**.

 - **BVHAcceleration** : `Boolean`

    Whether to use BVH Accelerated raycasting. Requires [three-mesh-bvh](https://github.com/gkjohnson/three-mesh-bvh) and Three.js r123 or later. Default is **true**.

 - **canvas** : `HTMLCanvasElement`

    The canvas to use for displaying the rendered image.

 - **downloadInterval** : `Integer`

    How many samples per pixel completed before downloading an in-progress image. Default is **null**.

 - **fps** : `Number`

    How often you want the image to update using the automatic frame limiting feature.

 - **lightSamples** : `Integer`

    How many direct light samples to take per ambient light sample. This option helps generate softer shadows in less time, but also darkens the image as a side effect.

 - **maxSamples** : `Integer`

    How many samples per pixel before completing the render and downloading the image. Default is **null**.

 - **nextFrame** : `Function`

    A function to invoke after reaching the desired amount of samples and downloading the resulting image. This option is ignored when `maxSamples` is undefined.

 - **pixelBatchSize** : `Integer`

    How many pixels to render between each screen update. This option is ignored when `fps` is defined. Default is the number of pixels on screen.

 - **recursiveLighting** : `Boolean`

    Whether to enable recursive direct light bouncing. This option fixes refractive material shadows and adds reflected light, but also generates refraction-related noise. Default is **false**.

 - **renderMode** : `MonteRay.DepthRenderMode`, `MonteRay.RandomRenderMode`, `MonteRay.LinearRenderMode`, `MonteRay.CenterRenderMode`

    What order to render the pixels on the screen. Default is **MonteRay.DepthRenderMode**.

&nbsp;

## Constants

### .VERSION : `String`

The current version of MonteRay.

### .DepthRenderMode
### .RandomRenderMode
### .LinearRenderMode
### .CenterRenderMode

These specify the order to render the pixels to render certain parts of the image first. Any can be used in the `renderMode` option when initializing a `MonteRay.PathtracingRenderer`.

&nbsp;

## Properties

### [.domElement](https://threejs.org/docs/#api/en/renderers/WebGLRenderer.domElement) : `HTMLCanvasElement`

&nbsp;

## Methods

### .download ( ) : `null`

Save the resulting rendered image by downloading at the current resolution.

### [.render](https://threejs.org/docs/#api/en/renderers/WebGLRenderer.render) ( scene : `Scene`, camera : `Camera` ) : `null`

### [.setPixelRatio](https://threejs.org/docs/#api/en/renderers/WebGLRenderer.setPixelRatio) ( ratio : `Number` ) : `null`

### [.setSize](https://threejs.org/docs/#api/en/renderers/WebGLRenderer.setSize) ( width: `Integer`, height : `Integer` ) : `null`