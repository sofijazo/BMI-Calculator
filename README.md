# BMI Calculator

BMI Calculator is a two-screen iOS app that calculates body mass index from height and weight. It was created as a learning project to practise model-view-controller structure, slider input, calculated results, and screen navigation in UIKit.

## Features

- Adjusts height and weight with sliders
- Calculates BMI using metric measurements
- Displays the result to one decimal place
- Changes the advice and background color for each BMI range
- Returns to the calculator for another result

## Built with

- Swift 5
- UIKit and storyboards
- Model-view-controller organization
- Xcode, targeting iOS 13 or later

## Run the app

1. Clone the repository.
2. Open `BMI Calculator.xcodeproj` in Xcode.
3. Select an iPhone or iPad simulator and press **Run**.

No API keys or external services are required. To use a physical device, select your own development team in the target's Signing & Capabilities settings.

## Project layout

- `BMI Calculator/Models/` contains the BMI value and calculation rules.
- `BMI Calculator/Controllers/` connects slider input, navigation, and result presentation.
- `BMI Calculator/Views/Base.lproj/Main.storyboard` defines both app screens.
- `BMI Calculator/Assets.xcassets/` contains backgrounds and app icons.

## Note

This app is an educational programming exercise. Its results and messages are not medical advice.

## Credits

This project is based on the BMI Calculator exercise from Angela Yu's Complete iOS App Development Bootcamp by [The App Brewery](https://www.appbrewery.co/). Course starter files and assets remain credited to Angela Yu and The App Brewery.

