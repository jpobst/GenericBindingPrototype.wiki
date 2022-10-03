We are prototyping a new feature for .NET for Android 8 that allows Java libraries to be bound directly from Maven repositories.  Additionally, it uses the `.pom` file provided to ensure that the dependencies needed by the Java library are met.

In order to get early testing and feedback, we are shipping a preview of this as a NuGet package that can be used from .NET 6/7.

> Note this is a proposed new .NET for Android 8 feature. There is no guarantee that it will ship in the final .NET 8.

This feature focuses on tackling two pain points of binding from Maven:
- Acquiring the `.jar`/`.aar` and the related `.pom` from Maven
- Using the `.pom` to verify that required Java dependencies are being fulfilled

## Getting Started

Create a new .NET Android Bindings library either through the VS "New Project" dialog or the command line:

```
dotnet new androidlib
```

Add the `Xamarin.AndroidMavenBindings.Preview` NuGet package to the library through VS or the command line:

```
dotnet add package Xamarin.Kotlin.StdLib
```

Let's take an example: Square's `okhttp3` version `4.9.3` available in [Maven](https://mvnrepository.com/artifact/com.squareup.okhttp3/okhttp/4.10.0).

> Editor's note: we have an [official binding](https://www.nuget.org/packages/Square.OkHttp3) for this library, but for the sake of an example.

Add a new `<AndroidMavenLibrary>` which specifies the Java artifact we want to bind:

```xml
<ItemGroup>
  <AndroidMavenLibrary Include="com.squareup.okhttp3:okhttp" Version="4.9.3" />
</ItemGroup>
```

> Note: By default, this pulls the library from Maven Central. There is also support for Google's Maven, custom Maven repositories, and local Java artifact files.  See [Advanced MavenDownloadTask Usage](AndroidMavenBindings-MavenDownloadTask-Advanced-Scenarios) for more details.

If you compile the binding now, the library will be automatically downloaded from Maven as well as the associated `.pom` file.