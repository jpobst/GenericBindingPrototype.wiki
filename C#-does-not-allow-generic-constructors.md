## Description

In Java, a class constructor can have a generic parameter.

**Example:**

Real world example: [android.hardware.camera2.params.OutputConfiguration](https://developer.android.com/reference/android/hardware/camera2/params/OutputConfiguration?hl=en#OutputConfiguration(android.util.Size,%20java.lang.Class%3CT%3E))

```java
public <T> OutputConfiguration (@NonNull Size surfaceSize, @NonNull Class<T> klass) {
  throw new RuntimeException ("Stub!");
}
```

## Solution

To fix this case, when a generic parameter is detected in a type constructor we replace it with `Java.Lang.Object`:

```csharp
public OutputConfiguration (Size surfaceSize, Class<Java.Lang.Object> klass) {
  throw new RuntimeException("Stub!");
}
```