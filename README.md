# Awesome Ray Tracing [![CC0 License](assets/cc0-badge.png)](https://creativecommons.org/publicdomain/zero/1.0/)

A curated list of ray tracing resources.
PR's welcome!

<img src="assets/recursive-raytrace-sphere.png" alt="Recursive ray traced sphere" width="200">
<img src="assets/glasses.png" alt="Ray traced glass objects" width="200">
<img src="assets/ray-traced-steel-balls.jpg" alt="Ray traced steel balls" width="200">
<img src="assets/global-illumination.jpg" alt="Global illumination render" width="200">
<img src="assets/alex-exterior.jpg" alt="Architectural ray tracing render" width="200">
<img src="assets/path-tracing.png" alt="Path traced scene" width="200">
<img src="assets/glass-ochem.png" alt="Glass render" width="200">
<img src="assets/glas-1000-enery.jpg" alt="Glass render" width="200">

## Table of Contents

- [Glossary of Terms](GLOSSARY.md)
- [What is Ray Tracing?](#what-is-ray-tracing)
- [Iconic Publications](#iconic-publications)
- [Path Tracing](#path-tracing)
- [Photon Mapping](#photon-mapping)
- [Math](#math)
- [Ray Casting](#ray-casting)
- [BxDF](#bxdf)
- [Sampling Methods](#sampling-methods)
- [Denoising, Filtering, and Reconstruction](#denoising-filtering-and-reconstruction)
- [Realtime](#realtime)
- [Reference Scenes](#reference-scenes)
- [News](#news)
- [APIs](#apis)
  - [Vulkan Ray Tracing](#vulkan-ray-tracing)
  - [Nvidia RTX](#nvidia-rtx)
  - [Microsoft DirectX Raytracing (DXR)](#microsoft-directx-raytracing-dxr)
  - [Nvidia OptiX](#nvidia-optix)

## Legend

| Icon | Meaning      |
| ---- | ------------ |
| 📖   | Reading      |
| 📺   | Video        |
| 💾   | Code / Asset |

---

## [Glossary of Terms](GLOSSARY.md)

## What is Ray Tracing?

<img src="assets/ray-trace-diagram.png" alt="Ray tracing diagram" width="200">

- 📺 [Ray Tracing Essentials - (2020) _Eric Haines_](https://www.youtube.com/playlist?list=PL5B692fm6--sgm8Uiava0IIvUojjFOCSR)
- 📺 [Disney's Practical Guide to Path Tracing - (2016) _Disney_](https://youtu.be/frLwRLS_ZR0)
- 📖 [What’s the Difference Between Ray Tracing and Rasterization? - (2018) _Brian Caulfield_](https://blogs.nvidia.com/blog/2018/03/19/whats-difference-between-ray-tracing-rasterization/)
- 📖 [Ray Tracing Resources Page - (2018) _Tomas Akenine-Möller, Eric Haines, Naty Hoffman, Angelo Pesce, Michał Iwanicki, and Sébastien Hillaire_](http://www.realtimerendering.com/raytracing.html)
- 📖 [An Introduction to Ray Tracing - (1991) _Andrew Glassner_](http://www.realtimerendering.com/raytracing/An-Introduction-to-Ray-Tracing-The-Morgan-Kaufmann-Series-in-Computer-Graphics-.pdf)
- 📖 [Physically Based Rendering Book (PBR) - (2018) _Matt Pharr, Wenzel Jakob, and Greg Humphreys_](http://www.pbr-book.org/)
- 📖 [Ray Tracing in One Weekend - (2016) _Peter Shirley_](http://in1weekend.blogspot.com/2016/01/ray-tracing-in-one-weekend.html)
  - 📖 [Ray Tracing: The Next Week - (2016) _Peter Shirley_](http://in1weekend.blogspot.com/2016/01/ray-tracing-second-weekend.html)
  - 📖 [Ray Tracing: The Rest of Your Life - (2016) _Peter Shirley_](http://in1weekend.blogspot.com/2016/03/ray-tracing-rest-of-your-life.html)
- 📺 [An Explanation of the Rendering Equation - (2019) _Eric Arnebäck_](https://www.youtube.com/watch?v=eo_MTI-d28s)
- 📺 [Ray Marching for Dummies! - (2018) _Martijn Steinrucken_](https://www.youtube.com/watch?v=PGtv-dBi2wE)
- 📺 [Rendering / Ray Tracing Course - (2017) _TU Wien_](https://www.youtube.com/playlist?list=PLujxSBD-JXgnGmsn7gEyN28P1DnRZG7qi)

## Iconic Publications

- 📖 [Some Techniques for Shading Machine Renderings of Solids - (1968) _Arthur Appel_](http://graphics.stanford.edu/courses/Appel.pdf)
- 📖 [An Improved Illumination Model for Shaded Display - (1979) _Turner Whitted_](https://dl.acm.org/doi/10.1145/358876.358882)
- 📖 [The Rendering Equation - (1986) _James T. Kajiya_](https://dl.acm.org/doi/10.1145/15922.15902)
- 📖 [Robust Monte Carlo Methods for Light Transport Simulation - (1997) _Eric Veach_](https://graphics.stanford.edu/papers/veach_thesis/)
- 📖 [Global Illumination Compendium - (2003) _Philip Dutré_](https://people.cs.kuleuven.be/~philip.dutre/GI/TotalCompendium.pdf)

## Path Tracing

- 📖 [Path Tracing - (2017) _Fabio Pellacini and Steve Marschner_](https://web.archive.org/web/20220526211452id_/https://pellacini.di.uniroma1.it/teaching/graphics17b/lectures/12_pathtracing.pdf)
- 📖 [Path Tracing in Production - (2018) _Luca Fascione, Johannes Hanika, Rob Pieké, Ryusuke Villemin, Christophe Hery, Manuel Gamito, Luke Emrose, and André Mazzone_](https://jo.dreggn.org/path-tracing-in-production/2018/index.html)
- 📖 [Path Tracing Coherency - _Anders Lindqvist_](https://www.breakin.se/learn/pathtracing-coherency.html)
- 📖 [Path Traced Depth of Field and Bokeh - (2018) _Alan Wolfe_](https://blog.demofox.org/2018/07/04/pathtraced-depth-of-field-bokeh/)
- 📖 [Daily Path Tracer - (2018) _Aras Pranckevičius_](http://aras-p.info/blog/2018/03/28/Daily-Pathtracer-Part-0-Intro/)
- 📖 [Microfacet-based Normal Mapping for Robust Monte Carlo Path Tracing - (2017) _Vincent Schüssler, Eric Heitz, Johannes Hanika, Carsten Dachsbacher_](https://jo.dreggn.org/home/2017_normalmap.pdf)

## Photon Mapping

- 📖 [Photon Mapping - _Zack Waters_](https://web.cs.wpi.edu/~emmanuel/courses/cs563/write_ups/zackw/photon_mapping/PhotonMapping.html)

## Math

<img src="assets/inner-product-angle.png" alt="Inner product angle" width="200">

- 📖 [PBRT Chapter 2 Geometry and Transformations - (2018) _Matt Pharr, Wenzel Jakob, and Greg Humphreys_](http://www.pbr-book.org/3ed-2018/Geometry_and_Transformations.html)
- 📖 [PBRT Chapter 3 Shapes - (2018) _Matt Pharr, Wenzel Jakob, and Greg Humphreys_](http://www.pbr-book.org/3ed-2018/Shapes.html)
- 📖 [Immersive Math - Linear Algebra - (2015) _J. Ström, K. Åström, and T. Akenine-Möller_](http://immersivemath.com/ila/index.html)
- 📺 [Linear Algebra - _Khan Academy_](https://www.khanacademy.org/math/linear-algebra)

## Ray Casting

<img src="assets/ray-triangle.png" alt="Ray triangle intersection" width="200">
<img src="assets/bounding-volume-hierarchy.png" alt="Bounding volume hierarchy example" width="200">

- 📖 [Ray-Triangle Intersection: Geometric Solution - _Scratchapixel_](https://www.scratchapixel.com/lessons/3d-basic-rendering/ray-tracing-rendering-a-triangle/ray-triangle-intersection-geometric-solution)
- 📖 [Realtime Rendering Object/Object Intersection Page - (2019) _Eric Haines_](http://www.realtimerendering.com/intersections.html)
- 📖 [Introduction to Acceleration Structures - _Scratchapixel_](https://www.scratchapixel.com/lessons/3d-basic-rendering/introduction-acceleration-structure/bounding-volume.html)
- 📖 [PBRT Chapter 4 Primitives and Intersection Acceleration - (2018) _Matt Pharr, Wenzel Jakob, and Greg Humphreys_](http://www.pbr-book.org/3ed-2018/Primitives_and_Intersection_Acceleration.html)
- 📖 [Dynamic BVH - (2019) _Erin Catto_](https://box2d.org/files/ErinCatto_DynamicBVH_Full.pdf)
- 📺 [How to Make 3D Fractals](https://www.youtube.com/watch?v=svLzmFuSBhk)

## BxDF

<img src="assets/bsdf.png" alt="Bidirectional scattering distribution function" width="200">

- 📖 [PBRT Chapter 5.6 Surface Reflection - (2018) _Matt Pharr, Wenzel Jakob, and Greg Humphreys_](http://www.pbr-book.org/3ed-2018/Color_and_Radiometry/Surface_Reflection.html)
- 📖 [PBRT Chapter 8 Reflection Models - (2018) _Matt Pharr, Wenzel Jakob, and Greg Humphreys_](http://www.pbr-book.org/3ed-2018/Reflection_Models.html)
- 📖 [PBRT Chapter 9 Materials - (2018) _Matt Pharr, Wenzel Jakob, and Greg Humphreys_](http://www.pbr-book.org/3ed-2018/Materials.html)
- 📖 [PBRT Chapter 11 Volume Scattering - (2018) _Matt Pharr, Wenzel Jakob, and Greg Humphreys_](http://www.pbr-book.org/3ed-2018/Volume_Scattering.html)
- 📺 [Geometric Optics Playlist - (2013) _Doc Schuster_](https://www.youtube.com/playlist?list=PLLUpvzaZLf3IB4GEhaCg7L3ioiLkHLk7Q)
- 📖 [Physically Based Sky, Atmosphere, and Cloud Rendering in Frostbite - (2016) _Sebastien Hillaire_](https://media.contentapi.ea.com/content/dam/eacom/frostbite/files/s2016-pbs-frostbite-sky-clouds-new.pdf)
- 📖 [Revisiting Physically Based Shading in ImageWorks - (2017) _Christopher Kulla & Alejandro Conty_](https://blog.selfshadow.com/publications/s2017-shading-course/imageworks/s2017_pbs_imageworks_slides.pdf)
- 📖 [A Multi-Faceted Exploration Part 1 - (2018) _Stephen Hill_](https://blog.selfshadow.com/2018/05/13/multi-faceted-part-1/)
  - 📖 [A Multi-Faceted Exploration Part 2 - (2018) _Stephen Hill_](https://blog.selfshadow.com/2018/06/04/multi-faceted-part-2/)
  - 📖 [A Multi-Faceted Exploration Part 3 - (2018) _Stephen Hill_](https://blog.selfshadow.com/2018/08/05/multi-faceted-part-3/)

## Sampling Methods

<img src="assets/hammersley-set-2d.png" alt="Hammersley set in 2D" width="200">

- 📖 [PBRT Chapter 7 - (2018) _Matt Pharr, Wenzel Jakob, and Greg Humphreys_](http://www.pbr-book.org/3ed-2018/Sampling_and_Reconstruction.html)
- 📖 [Generating Random Points in a Sphere - (2018) _Karthik Karanth_](https://karthikkaranth.me/blog/generating-random-points-in-a-sphere/)
- 📖 [Robust Monte Carlo Methods Chapters 2, 9, & 11 - (1997) _Eric Veach_](https://graphics.stanford.edu/papers/veach_thesis/)
- 📖 [Flavors of Sampling in Ray Tracing - (2018) _Peter Shirley_](http://psgraphics.blogspot.com/2018/10/flavors-of-sampling-in-ray-tracing.html)
- 📺 [Continuous Multiple Importance Sampling - SIGGRAPH 2020 - (2020) _Rex West, Iliyan Georgiev, Adrien Gruson, Toshiya Hachisuka_](https://youtu.be/dxFSwplfdpk)
- 📖 [Position-Free Monte Carlo Simulation for Arbitrary Layered BSDFs - (2018) _Yu Guo, Miloš Hašan, Shuang Zhao_](https://shuangz.com/projects/layered-sa18/)
- 📖 [Monte Carlo Integration - _Anders Lindqvist_](https://www.breakin.se/mc-intro/)
- 📖 [Monte Carlo Integration Explanation in 1D - (2018) _Alan Wolfe_](https://blog.demofox.org/2018/06/12/monte-carlo-integration-explanation-in-1d/)
- 📖 [Importance Sampling techniques for GGX with Smith Masking-Shadowing Part 1 - (2018) _Joe Schutte_](https://schuttejoe.github.io/post/ggximportancesamplingpart1/)
  - 📖 [Importance Sampling techniques for GGX with Smith Masking-Shadowing Part 2 - (2018) _Joe Schutte_](https://schuttejoe.github.io/post/ggximportancesamplingpart2/)
- 📖 [Double Hierarchies for Directional Importance Sampling in Monte Carlo Rendering - (2018) _Norbert Bus and Tamy Boubekeur_](http://www.jcgt.org/published/0006/03/02/)
- 📖 [Importance Sampling of Many Lights with Adaptive Tree Splitting - (2018) _Alejandro Conty and Christopher Kulla_](https://www.highperformancegraphics.org/wp-content/uploads/2018/Papers-Session1/HPG2018_ImportanceSamplingManyLights.pdf)
- 📖 [Monte Carlo Methods for Volumetric Light Transport Simulation - (2018) _Jan Novák, Iliyan Georgiev, Johannes Hanika, and Wojciech Jarosz_](http://iliyan.com/publications/VolumeSTAR)

## Denoising, Filtering, and Reconstruction

<img src="assets/noise-salt-and-pepper.png" alt="Salt and pepper noise" width="200">

- 📺 [RTX Coffee Break: Ray Tracing and Denoising - (2018) _Edward Lu_](https://news.developer.nvidia.com/rtx-coffee-break-ray-tracing-and-denoising/)
- 📺 [RTX Coffee Break: Ray Traced Reflections and Denoising - (2018) _Edward Lu_](https://news.developer.nvidia.com/rtx-coffee-break-ray-traced-reflections-and-denoising-952-minutes/)
- 📖 [Spatiotemporal Variance-Guided Filtering: Real-Time Reconstruction for Path-Traced Global Illumination - (2017) _Christoph Schied, Anton Kaplanyan, Chris Wyman, Anjul Patney, Chakravarty R. Alla Chaitanya, John Burgess, Shiqiu Liu, Carsten Dachsbacher, Aaron Lefohn, Marco Salvi_](http://cg.ivd.kit.edu/svgf.php)
- 📖 [Multidimensional Adaptive Sampling and Reconstruction for Ray Tracing - (2008) _Toshiya Hachisuka, Wojciech Jarosz, Richard Peter Weistroffer, Kevin Dale, Greg Humphreys, Matthias Zwicker, and Henrik Wann Jensen_](http://graphics.ucsd.edu/~henrik/papers/multidimensional_adaptive_sampling/)

## Realtime

- 📖 [Real-Time Rendering Chapter - (2018) _Tomas Akenine-Möller, Eric Haines, Naty Hoffman, Angelo Pesce, Michał Iwanicki, and Sébastien Hillaire_](http://www.realtimerendering.com/Real-Time_Rendering_4th-Real-Time_Ray_Tracing.pdf)
- 📺 [Real-Time Raytracing for Interactive Global Illumination Workflows in Frostbite / Shiny Pixels and Beyond: Real-Time Raytracing at SEED - (2018) _Sébastien Hillaire, Johan Andersson, and Colin Barré-Brisebois_](https://youtu.be/rhlGBCSv02M)
- 📖 [Real-Time Ray Tracing of Correct* Soft Shadows - (2018) _Stephen Hill and Morgan McGuire_](http://advances.realtimerendering.com/s2018/s2018_real_time_correct_soft_shadows.pdf)
- 📺 [Stochastic All the Things: Raytracing in Hybrid Real-Time Rendering - (2018) _Tomasz Stachowiak_](https://www.youtube.com/watch?v=YwV4GOBdFXo)
- 📖 [Adopting Lessons From Offline Ray-Tracing to Real-Time Ray-Tracing for Practical Pipelines - (2018) _Matt Pharr_](http://advances.realtimerendering.com/s2018/Pharr%20-%20Advances%20in%20RTR%20-%20Real-time%20Ray%20Tracing.pdf)
- 📖 [Game Ray Tracing: State-of-the-Art and Open Problems - (2018) _Colin Barré Brisebois_](https://www.highperformancegraphics.org/wp-content/uploads/2018/Keynote1/HPG2018_RealTimeRayTracing.pdf)

## Reference Scenes

<img src="assets/cornell-box.png" alt="Cornell box" width="200">
<img src="assets/stanford-bunny.png" alt="Stanford bunny" width="200">

- 💾 [Intel Samples Library](https://www.intel.com/content/www/us/en/developer/topic-technology/graphics-research/samples.html)
- 💾 [KhronosGroup glTF Samples](https://github.com/KhronosGroup/glTF-Sample-Assets/tree/main)
- 💾 [McGuire Computer Graphics Archive](http://casual-effects.com/data/index.html)
- 💾 [Benedikt Bitterli](https://benedikt-bitterli.me/resources/)
- 💾 [PBRT Scenes v3](https://www.pbrt.org/scenes-v3.html)
- 💾 [ORCA: Open Research Content Archive](https://developer.nvidia.com/orca)
- 💾 [Disney Data Sets](https://www.disneyanimation.com/data-sets/)
- 💾 [University of Utah: Utah Teapot](https://graphics.cs.utah.edu/teapot/)

## News

- 📖 [Graphics Programming Weekly - _Jendrik Illner_](https://www.jendrikillner.com/post/)

## APIs

- [Vulkan Ray Tracing](https://www.khronos.org/blog/ray-tracing-in-vulkan)
- [Nvidia RTX](https://developer.nvidia.com/rtx)
- [Microsoft DirectX Raytracing (DXR)](https://blogs.msdn.microsoft.com/directx/2018/03/19/announcing-microsoft-directx-raytracing/)
- [Nvidia OptiX](https://developer.nvidia.com/optix)
- [AMD Radeon-Rays](https://gpuopen.com/radeon-rays/)
- [Intel Embree](http://embree.github.io/)

### Vulkan Ray Tracing

- 📖 [Ray Tracing In Vulkan - (2020) _Khronos_](https://www.khronos.org/blog/ray-tracing-in-vulkan)
- 📖 [Vulkan Ray Tracing Tutorials - (2020) _Nvidia_](https://github.com/nvpro-samples/vk_raytracing_tutorial_KHR)

### Nvidia RTX

- 📖 [NVIDIA Vulkan Ray Tracing Tutorial - (2018) _NVidia_](https://developer.nvidia.com/rtx/raytracing/vkray)
- 📖 [Introduction to Real-Time Ray Tracing with Vulkan - (2018) _Nuno Subtil_](https://devblogs.nvidia.com/vulkan-raytracing/)
- 📖 [Vulkan Raytracing Tutorials - (2018) _iOrange_](https://iorange.github.io/p02/TeapotAndBunny.html)
- 📺 [Video Series: Practical Real-Time Ray Tracing With RTX - (2018) _Nvidia_](https://devblogs.nvidia.com/practical-real-time-ray-tracing-rtx/)
- 📖 [Effectively Integrating RTX Ray Tracing into a Real-Time Rendering Engine - (2018) _Juha Sjoholm_](https://devblogs.nvidia.com/effectively-integrating-rtx-ray-tracing-real-time-rendering-engine/)

### Microsoft DirectX Raytracing (DXR)

- 📺📖 [Introduction to DirectX Raytracing - (2018) _Chris Wyman, Shawn Hargreaves, Peter Shirley, Colin Barré-Brisebois_](http://intro-to-dxr.cwyman.org/)
- 📖 [DX12 Ray Tracing Tutorials - (2018) _Martin-Karl Lefrançois and Pascal Gautron_](https://news.developer.nvidia.com/dx12-raytracing-tutorials/)
- 💾 [DXRPathTracer](https://github.com/TheRealMJP/DXRPathTracer)
- 📺 [Real-Time Ray Tracing for Interactive Global Illumination Workflows in Frostbite - (2018) _Sebastien Hillaire, Charles de Rousiers, Diede Apers and Petter Edblom_](https://devblogs.nvidia.com/video-real-time-ray-tracing-workflows-frostbite/)

### Nvidia OptiX

- 📖 [How to Get Started with OptiX 7 - (2019) _Nvidia_](https://devblogs.nvidia.com/how-to-get-started-with-optix-7/)
- 📖 [Ray Tracing The Next Week in OptiX - (2018) _João Vítor Silva_](https://joaovbs96.github.io/posts/next-week/)
  - 📖 [Ray Tracing The Rest of Your Life in OptiX - (2019) _João Vítor Silva_](https://joaovbs96.github.io/posts/rest-life/)
- 💾 [optix_advanced_samples - (2018) _Nvidia_](https://github.com/nvpro-samples/optix_advanced_samples)
