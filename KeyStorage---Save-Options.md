#KeyStorage - Save Options

The below details the KeyStorage options available to save key values using one of the keyStorage providers.


##Write Options

<b>setString</b> - Saves String value to the provided key

```swift
keyStoreProvider.setString(forKey: "your-key", value: "hello")
```

<b>setInt</b> - Saves Integer value to the provided key

```swift
keyStoreProvider.setInt(forKey: "your-key", value: 1)
```

<b>setBool</b> - Saves Boolean value to the provided key

```swift
keyStoreProvider.setBool(forKey: "your-key", value: true)
```

<b>setDate</b> - Saves Date value to the provided key

```swift
keyStoreProvider.setDate(forKey: "your-key", value: Date())
```

<b>setDouble</b> - Saves Double value to the provided key

```swift
keyStoreProvider.setDouble(forKey: "your-key", value: 1.234)
```

<b>setFloat</b> - Saves Float value to the provided key

```swift
keyStoreProvider.setFloat(forKey: "your-key", value: 1.234)
```

<b>setURL</b> - Saves URL value to the provided key

```swift
keyStoreProvider.setURL(forKey: "your-key", value: URL(string: "http://bencoding.com")!)
```

<b>setArray</b> - Saves an NSArray value to the provided key

```swift
let array = [1,2,3,4]
keyStoreProvider.setArray(forKey: "your-key", value: array as NSArray)
```

<b>setDictionary</b> - Saves NSDictionary value to the provided key

```swift
let dict = [
    "a" : ["fname": "abc", "lname": "def"]
    ,   "b" : ["fname": "ghi", "lname": "jkl"]
]
keyStoreProvider.setDictionary(forKey: "your-key", value: dict as NSDictionary)
```