# textfield_plus

**textfield_plus** is a highly customizable and easy-to-use text field widget for Flutter.

## 🌟 Features
- Custom styles for borders, hint text, and labels.
- Support for prefix and suffix icons.
- Validation and error handling.
- Customizable input formatters.

## 📥 Installation
To install **textfield_plus**, add the following to your `pubspec.yaml`:

```yaml
dependencies:
  textfield_plus: ^latest





## Usage

import 'package:textfield_plus/textfield_plus.dart';

// Usage example
CustomTextField(
  controller: _controller,
  hintText: 'Enter text here',
  prefixIcon: Icon(Icons.text_fields),
  validator: (value) {
    if (value.isEmpty) {
      return 'This field cannot be empty';
    }
    return null;
  },
),



![screenshot1](https://github.com/user-attachments/assets/8bfa5418-6e14-49e5-8513-75dc817bdea3)
![screenshot2](https://github.com/user-attachments/assets/4cf3d8eb-f554-48c8-ac23-83b9fd89dce8)

