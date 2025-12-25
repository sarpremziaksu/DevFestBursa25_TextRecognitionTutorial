# Building an App Can See: A Live CameraX + ML Kit Workshop

Welcome to the code repository for my DevFest Bursa 2025 session.

In this 45-minute live-coding session, we explored how to combine the modern Android camera library (CameraX) with Google's on-device machine learning tools (ML Kit) to create an app that can read and extract text from the real world in real-time.

## The definition of visual
To understand about "to make our apps see", we need to understand about the process of true vision through our eyes to our brains.

<img src="https://www.alphazoneeyeclinic.com/wp-content/uploads/2021/09/sight_and_brain_pathway.png" width=600 height=492 margin=auto/>

When we look at the objects, the light comes from the object hits the retina and some special cells at retina creates electrical signals which travle through our brains. And finally, our brain processes the signals into the images we see.

This goes as similar as the apps which can see: They have eyes to create data which will be processed by the brain. And those are CameraX and ML Kit.

## The eyes of the apps: CameraX
<img src="https://miro.medium.com/v2/resize:fit:1400/1*h1cRI5HjZWOBPj737cDLAg.jpeg" width=1400 height=615 margin=auto/>

CameraX is a Jetpack library, built to help make camera app development easier and improves the developer experience in several key ways.

CameraX emphasizes use cases, which allow you to focus on the task you need to get done instead of managing device-specific nuances. Most common camera use cases are preview, image analysis, image and video capture.

## The brain of the apps: ML Kit
<img src="https://storage.googleapis.com/gweb-developer-goog-blog-assets/images_archive/original_images/ml-kit-logo.png" width=1600 height=468 margin=auto/> 

ML Kit brings Google’s machine learning expertise to mobile developers in a powerful and easy-to-use package to make iOS and Android apps more engaging, personalized, and helpful with solutions that are optimized to run on device.

ML Kit’s processing happens on-device. This makes it fast and unlocks real-time use cases like processing of camera input. ML Kit also combines best-in-class machine learning models with advanced processing pipelines and offer these through easy-to-use APIs to enable powerful use cases in the apps.

## Getting started:
1. Clone the repository:

<pre> <code> git clone https://github.com/sarpremziaksu/DevFestBursa25_TextRecognitionTutorial.git <br class="ProseMirror-trailingBreak"></code> </pre>

2. Checkout the starter branch:

<pre> <code> git checkout starter <br class="ProseMirror-trailingBreak"></code> </pre>

3. <strong>Open in Android Studio</strong> and sync Gradle.

## Key dependencies for this project:
<pre>
  <code>
    androidx-camera-camera2 = { module = "androidx.camera:camera-camera2", version.ref = "cameraCamera2" }
    androidx-camera-extensions = { module = "androidx.camera:camera-extensions", version.ref = "cameraCamera2" }
    androidx-camera-lifecycle = { module = "androidx.camera:camera-lifecycle", version.ref = "cameraCamera2" }
    androidx-camera-view = { module = "androidx.camera:camera-view", version.ref = "cameraCamera2" }
    text-recognition = { group = "com.google.mlkit", name = "text-recognition", version.ref = "textRecognition" }
    translate = { module = "com.google.mlkit:translate", version.ref = "translate" }
  </code>
</pre>
 
