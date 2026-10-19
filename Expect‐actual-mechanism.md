* use interfaces for behavioral variations rather than expect/actual
* mechanism acts as a strict software contract across projects source sets
* **expect**
   * used in _commonMain_ to declare a function without a body
   * it is the promise to the compiler that a native implementation will be provided
* **actual**
   * used in platform-specific folders to fulfill promise using native APIs
* complier safety - compiler enforces this contract
* platform specific bugs are not shared across the app
