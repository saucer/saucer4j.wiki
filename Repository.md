We use Jitpack for our artifact hosting.

<details>
  <summary>Maven</summary>
  
  ```xml
  <repositories>
    <repository>
      <id>jitpack.io</id>
      <url>https://jitpack.io</url>
    </repository>
  </repositories>
  ```
</details>

<details>
  <summary>Gradle</summary>
  
  ```gradle
allprojects {
	repositories {
		maven { url 'https://jitpack.io' }
	}
}
  ```
</details>
