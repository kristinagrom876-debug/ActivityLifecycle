# Лабораторная работа № 6. Задание 1. ActivityLifecycle

В MainActivity добавила вывод названий методов в Logcat. При запуске увидела onCreate → onStart → onResume.

Свернула приложение. Вызвались onPause и onStop. Когда вернулась, сработали onRestart → onStart → onResume.

При повороте экрана после onPause и onStop вызвался onDestroy, затем снова onCreate → onStart → onResume. При сворачивании Activity сохранилась, а при повороте создалась заново.

<img src="result.png" width="100%" alt="Вызовы методов ActivityLifecycle в Logcat Android Studio">
