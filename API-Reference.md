## Constructor

### MonteRay.PathtracingRenderer( options : `object` )

options - (optional) An object with properties to initialize the renderer.

 - canvas : `HTMLCanvasElement`

    The canvas to use for displaying the rendered image.

 - alpha : `Boolean`

    Whether to enable transparency in the image. Default is **false**.

 - fps : `Number`

    How often you want the image to update using the automatic frame limiting feature.

 - BVHAcceleration : `Boolean`

    Whether to use BVH Accelerated raycasting. Requires [three-mesh-bvh](https://github.com/gkjohnson/three-mesh-bvh) and Three.js r123 or later. Default is **true**.

 - pixelBatchSize : `Number`

    How many pixels to render between each screen update. This option is ignored when `fps` is defined. Default is the number of pixels on screen.

 - downloadInterval : `Number`

    How many samples per pixel completed before downloading an in-progress image. Default is **null**.

 - maxSamples : `Number`

    How many samples per pixel before completing the render and downloading the image. Default is **null**.

 - advancedLighting : `Boolean`

    Whether to use exact lighting and enable caustics. This option slows down the rendering process, so do not enable unless you need to. Default is **false**.

 - recursiveLighting : `Boolean`

    Whether to enable recursive direct light bouncing. This option fixes refractive material shadows and adds reflected light, but also generates refraction-related noise. Default is **false**.

 - lightSamples : `Number`

    How many direct light samples to take per ambient light sample. This option helps generate softer shadows in less time, but also darkens the image as a side effect.

 - nextFrame : `Function`

    A function to invoke after reaching the desired amount of samples and downloading the resulting image. This option is ignored when `maxSamples` is undefined.
