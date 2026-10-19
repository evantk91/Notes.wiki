* Three dominant frameworks
   * React Native
      * uses Javascript and relies on a software "bridge"
      * fastest path for teams with web dev experience looking to launch a MVP
   * Flutter
      * bypasses native components entirely
      * uses SKIA graphics engine to draw a completely custom UI
   * Kotlin Multiplatform 
      * share the app's business logic while plugging that logic into native UI toolkits
* Evaluation criteria
   * performance - compiled approaches (KMP, flutter) are more performant
   * platform API access - KMP provides direct line to native hardware APIs
   * team skills - RN leverages existing web developers, KMP leverages native experience
* commonMain
   * shared KMP module
   * where you write the logic shared by both platforms
   * platform agnostic code
* Kotlin complier translates into native language each platform understands
* **expect** and **actual** keywords
   * when "how" differs between platforms
   * each platform provides the actual implementation
   * you expect the functionality in commonMain