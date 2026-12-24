UNIT MARKER - ANDROID APK BUILD PROJECT

මෙම project එක Android Studio හෝ GitHub Actions මගින් APK එකක් build කිරීමට සකස් කර ඇත.

GitHub මගින් APK හදන ආකාරය:
1. ZIP එක Extract කරන්න.
2. ඇතුළත ඇති build.gradle, settings.gradle, app ෆෝල්ඩරය සහ .github ෆෝල්ඩරය ඔබගේ GitHub repository එකේ ROOT එකට upload කරන්න.
   (උදා: https://github.com/dulazrhythm-debug/Unit-Marker)
3. සියලුම files commit කරන්න.
4. GitHub repository එකේ Actions tab එක විවෘත කරන්න.
5. 'Build Unit Marker APK' workflow එක තෝරන්න.
6. 'Run workflow' ඔබන්න. නැතිනම් main/master branch එකට push කළ විට build එක ස්වයංක්‍රීයව ආරම්භ වේ.
7. Build සාර්ථක වූ පසු workflow run එක විවෘත කර Artifacts යටතේ Unit-Marker-debug-apk download කරන්න.
8. ZIP එක Extract කර app-debug.apk Android phone එකට install කරන්න.

Android Studio:
- Android Studio > Open > මේ project folder එක තෝරන්න.
- Gradle sync ඉවර වූ පසු Build > Build Bundle(s) / APK(s) > Build APK(s).

අවශ්‍යතා:
- JDK 17
- Gradle 8.7
- Android Gradle Plugin 8.6.1
- Android SDK Platform 35

සටහන:
- GitHub Actions workflow එක Gradle 8.7, JDK 17 සහ Android SDK Platform 35 ස්වයංක්‍රීයව සකස් කරයි.
- මෙය debug APK එකක් නිපදවයි. Play Store සඳහා අවශ්‍ය signed release APK/AAB එක වෙනම signing configuration එකක් සමඟ සකස් කළ යුතුය.
- විෂය දත්ත ඔබ ලබාදුන් ලැයිස්තුව මත පදනම් වේ; NIE හි සෑම නිල subtopic එකක්ම බවට වෙනම සහතිකයක් නොවේ.
