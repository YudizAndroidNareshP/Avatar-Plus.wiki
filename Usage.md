## Basic Usage

### 1. Simple Avatar
Generate a basic avatar with default settings:
```dart
AvatarPlus("Jonny")
```

### 2. Custom Size Avatar
Set specific dimensions for your avatar:
```dart
AvatarPlus(
  "Jonny",
  height: 100,
  width: 100,
)
```

### 3. Transparent Background
Create an avatar with a transparent background:
```dart
AvatarPlus(
  "Jonny",
  trBackground: true,
)
```

## Advanced Usage

### 1. Generate Avatar String
Get the SVG code as a string:
```dart
String svgCode = AvatarPlusGen.instance.generate("Jonny");
print(svgCode);
```

### 2. In ListView
Display multiple avatars in a list:
```dart
ListView.builder(
  itemCount: names.length,
  itemBuilder: (context, index) {
    return Card(
      child: ListTile(
        leading: AvatarPlus(
          names[index],
          height: 50,
          width: 50,
        ),
        title: Text(names[index]),
      ),
    );
  },
)
```

### 3. In GridView
Display avatars in a grid:
```dart
GridView.builder(
  gridDelegate: const SliverGridDelegateWithFixedCrossAxisCount(
    crossAxisCount: 3,
    childAspectRatio: 1,
  ),
  itemCount: names.length,
  itemBuilder: (context, index) {
    return Card(
      child: AvatarPlus(names[index]),
    );
  },
)
```

### 4. Complete Example
A full example showing various features:
```dart
class Example extends StatelessWidget {
  const Example({super.key});

  @override
  Widget build(BuildContext context) {
    return Scaffold(
      appBar: AppBar(
        title: const Text('Avatar Plus Example'),
      ),
      bottomNavigationBar: const Column(
        crossAxisAlignment: CrossAxisAlignment.center,
        mainAxisSize: MainAxisSize.min,
        children: [
          Text(
            "Avatar Plus",
            style: TextStyle(fontSize: 40),
          ),
          Text("Yudiz Solutions Limited © 2024"),
          SizedBox(height: 20)
        ],
      ),
      body: Center(
        child: AvatarPlus(
          "jonny",
          height: MediaQuery.of(context).size.width - 20,
          width: MediaQuery.of(context).size.width - 20,
        ),
      ),
    );
  }
}
```

## Best Practices

### 1. Memory Management
When using many avatars, consider caching the SVG strings:
```dart
class AvatarCache {
  static final Map<String, String> _cache = {};
  
  static String getAvatar(String name) {
    if (!_cache.containsKey(name)) {
      _cache[name] = AvatarPlusGen.instance.generate(name);
    }
    return _cache[name]!;
  }
}
```

### 2. Responsive Design
Make your avatars responsive to screen size:
```dart
AvatarPlus(
  "Jonny",
  height: MediaQuery.of(context).size.width * 0.2,
  width: MediaQuery.of(context).size.width * 0.2,
)
```

### 3. Error Handling
Implement proper error handling:
```dart
try {
  final avatar = AvatarPlus("Jonny");
  // Use avatar
} catch (e) {
  print('Error generating avatar: $e');
  // Show fallback avatar
}
```

## Tips & Tricks

1. **Performance**: For lists with many avatars, use `const` when possible
2. **Sizing**: Always provide both height and width for consistent rendering
3. **Background**: Use `trBackground: true` when placing over colored backgrounds
4. **Text Input**: Keep input text reasonably short for best results

## Demo Screenshots

| Basic Avatar | Custom Size | Grid Layout |
|:-----------:|:-----------:|:-----------:|
| <img src="https://raw.githubusercontent.com/YudizAndroidNareshP/Avatar-Plus/main/screenshots/screen-1.png" width="200"/> | <img src="https://raw.githubusercontent.com/YudizAndroidNareshP/Avatar-Plus/main/screenshots/screen-2.png" width="200"/> | <img src="https://raw.githubusercontent.com/YudizAndroidNareshP/Avatar-Plus/main/screenshots/demo.gif" width="200"/> |

## Common Issues

1. **Size Issues**: Always specify both height and width
2. **Performance**: Cache SVG strings for frequently used avatars
3. **Layout**: Use appropriate constraints in parent widgets

Need more help? Check our [Troubleshooting Guide](./Troubleshooting) or create an [issue](https://github.com/YudizAndroidNareshP/Avatar-Plus/issues).