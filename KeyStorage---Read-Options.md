#KeyStorage - Read Options

The below details the KeyStorage options available to read key values using one of the KeyStorage providers.

Unless otherwise stated each "get" method includes an option to set a default value if no saved value exists.

<b>getString</b> - Returns a string, if exists, for the provided key.

```swift
//Returns a string for the requested key. If no key is saved, nil is returned.
keyStoreProvider.getString(forKey: "Hello")

//Returns a string for the requested key. If no key is saved, the defaultValue is returned.
keyStoreProvider.getString(forKey: "Hello", defaultValue: "Default value if nothing is saved")
```

<b>getInt</b> - Returns a Integer, if exists, for the provided key.

```swift
//Returns a Integer for the requested key. If no key is saved, 0 is returned.
keyStoreProvider.getInt(forKey: "Hello")

//Returns a Integer for the requested key. If no key is saved, the defaultValue is returned.
keyStoreProvider.getInt(forKey: "Hello", defaultValue: 42)
```

<b>getBool</b> - Returns a Boolean, if exists, for the provided key.

```swift
//Returns a Boolean for the requested key. If no key is saved, false is returned.
keyStoreProvider.getBool(forKey: "Hello")

//Returns a Boolean for the requested key. If no key is saved, the defaultValue is returned.
keyStoreProvider.getBool(forKey: "Hello", defaultValue: true)
```

<b>getDate</b> - Returns a Date, if exists, for the provided key.

```swift
//Returns a Date for the requested key. If no key is saved, nil is returned.
keyStoreProvider.getDate(forKey: "Hello")

//Returns a Date for the requested key. If no key is saved, the defaultValue is returned.
keyStoreProvider.getDate(forKey: "Hello", defaultValue: Date())
```

<b>getDouble</b> - Returns a Double, if exists, for the provided key.

```swift
//Returns a Double for the requested key. If no key is saved, 0 is returned.
keyStoreProvider.getDouble(forKey: "Hello")

//Returns a Double for the requested key. If no key is saved, the defaultValue is returned.
keyStoreProvider.getDouble(forKey: "Hello", defaultValue: 42.01)
```

<b>getFloat</b> - Returns a Float, if exists, for the provided key.

```swift
//Returns a Float for the requested key. If no key is saved, 0 is returned.
keyStoreProvider.getFloat(forKey: "Hello")

//Returns a Float for the requested key. If no key is saved, the defaultValue is returned.
keyStoreProvider.getFloat(forKey: "Hello", defaultValue: 42.01)
```

<b>getURL</b> - Returns a URL, if exists, for the provided key.

```swift
//Returns a URL for the requested key. If no key is saved, nil is returned.
keyStoreProvider.getURL(forKey: "Hello")

//Returns a URL for the requested key. If no key is saved, the defaultValue is returned.
keyStoreProvider.getURL(forKey: "Hello", defaultValue: URL(string: "http://bencoding.com")!)
```

<b>getArray</b> - Returns an NSArray, if exists, for the provided key.

```swift
//Returns an NSArray for the requested key. If no key is saved, nil is returned.
keyStoreProvider.getArray(forKey: "Hello")

```

<b>getDictionary</b> - Returns an NSDictionary, if exists, for the provided key.

```swift
//Returns an NSDictionary for the requested key. If no key is saved, nil is returned.
keyStoreProvider.getDictionary(forKey: "Hello")

```