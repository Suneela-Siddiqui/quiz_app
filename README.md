# 🧠 Flutter Quiz App

A simple and interactive **Quiz App** built with Flutter. Users can answer multiple-choice questions, view their results, and restart the quiz. This project demonstrates clean UI design, state management, and navigation in Flutter.

## 📁 Project Structure

```
lib/
├── main.dart                  # App entry point
├── quiz.dart                  # Root widget managing app flow
├── start_screen.dart          # Initial screen with start button
├── questions_screen.dart      # Displays quiz questions
├── answer_button.dart         # Widget for answer choices
├── results_screen.dart        # Final score/result screen
└── questions_summary/         # Summary of user answers
```

## 🎮 Features

- Start screen with "Start Quiz" option
- Multiple-choice questions with answer buttons
- Tracks user answers and score
- Summary screen showing selected vs correct answers
- Option to restart the quiz
- Simple and clean UI using Dart and Flutter widgets

## 🚀 Getting Started

Make sure you have [Flutter](https://docs.flutter.dev/get-started/install) installed on your system.

### 1. Clone the repository

```bash
git clone https://github.com/your-username/flutter_quiz_app.git
cd flutter_quiz_app
```

### 2. Get the dependencies

```bash
flutter pub get
```

### 3. Run the app

```bash
flutter run
```

> You can run it on an emulator or a physical device.

## 🛠️ Tech Stack

- Flutter & Dart
- Stateful and Stateless Widgets
- Custom components (`AnswerButton`, `QuestionsSummary`)
- Navigator / screen switching logic

## 📄 License

This project is licensed under the [MIT License](LICENSE).

## 🙌 Acknowledgements

Built with ❤️ using Flutter for learning and practice purposes.
