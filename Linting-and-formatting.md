Linting is the automated process of verifying the quality of code by catching common errors

Formatting is the automated process of verifying and fixing inconsistent code formatting: indentation, spaces, newlines, trailing commas, etc.

Both are implemented for our code through the [`ktlint`](https://pinterest.github.io/ktlint/) tool. It automatically lints and formats code; even [automatically for pull requests](https://github.com/BotsBurgh/BOTSBURGH-FTC-2024-25/actions).

# How to format code in Android Studio

Occasionally your pull request will not pass the checks due to improper formatting. You can usually fix this automatically through Android Studio, instead of reading the logs manually.

<details>
  <summary>Example failure</summary>

```
Starting a Gradle Daemon (subsequent builds will be faster)
> Task :TeamCode:lintKotlinAndroidTest NO-SOURCE
> Task :TeamCode:lintKotlinAndroidTestDebug NO-SOURCE
> Task :TeamCode:lintKotlinAndroidTestRelease NO-SOURCE
> Task :TeamCode:lintKotlinDebug NO-SOURCE
/home/runner/work/BOTSBURGH-FTC-2024-25/BOTSBURGH-FTC-2024-25/TeamCode/src/main/java/org/firstinspires/ftc/teamcode/RobotConfig.kt:9:3: Lint error > [standard:no-trailing-spaces] Trailing space(s)
/home/runner/work/BOTSBURGH-FTC-2024-25/BOTSBURGH-FTC-2024-25/TeamCode/src/main/java/org/firstinspires/ftc/teamcode/RobotConfig.kt:29:1: Lint error > [standard:indent] Unexpected indentation (4) (should be 5)
/home/runner/work/BOTSBURGH-FTC-2024-25/BOTSBURGH-FTC-2024-25/TeamCode/src/main/java/org/firstinspires/ftc/teamcode/RobotConfig.kt:30:1: Lint error > [standard:indent] Unexpected indentation (4) (should be 5)
/home/runner/work/BOTSBURGH-FTC-2024-25/BOTSBURGH-FTC-2024-25/TeamCode/src/main/java/org/firstinspires/ftc/teamcode/RobotConfig.kt:31:1: Lint error > [standard:indent] Unexpected indentation (4) (should be 5)
/home/runner/work/BOTSBURGH-FTC-2024-25/BOTSBURGH-FTC-2024-25/TeamCode/src/main/java/org/firstinspires/ftc/teamcode/RobotConfig.kt:34:1: Lint error > [standard:indent] Unexpected indentation (4) (should be 5)
/home/runner/work/BOTSBURGH-FTC-2024-25/BOTSBURGH-FTC-2024-25/TeamCode/src/main/java/org/firstinspires/ftc/teamcode/RobotConfig.kt:35:1: Lint error > [standard:indent] Unexpected indentation (4) (should be 5)
/home/runner/work/BOTSBURGH-FTC-2024-25/BOTSBURGH-FTC-2024-25/TeamCode/src/main/java/org/firstinspires/ftc/teamcode/RobotConfig.kt:36:1: Lint error > [standard:indent] Unexpected indentation (4) (should be 5)

FAILURE: Build failed with an exception.

* What went wrong:
Execution failed for task ':TeamCode:lintKotlinMain'.
> lintKotlinMain sources failed lint check

* Try:
> Run with --stacktrace option to get the stack trace.
> Run with --info or --debug option to get more log output.
> Run with --scan to get full insights.

* Get more help at https://help.gradle.org/

BUILD FAILED in 18s
```

[Source](https://github.com/BotsBurgh/BOTSBURGH-FTC-2024-25/actions/runs/9537193585/job/26284992261) (may be expired).

</details>

First, open up the Gradle tab in Android Studio and click the "Run anything" button.

<img width="1552" src="https://github.com/BotsBurgh/BOTSBURGH-FTC-2024-25/assets/59022059/8ab7f54e-cd93-4d18-890d-7efc4af1978c">

Next, type `formatKotlin` into the box.

<img width="716" src="https://github.com/BotsBurgh/BOTSBURGH-FTC-2024-25/assets/59022059/e85e4aa1-8d42-4665-88f0-5624b3234558">

Hit enter, and wait for it to finish formatting. Commit your changes and push, it should now pass CI!

If you need to do this repeatedly, you can create a Gradle run configuration for it.

<img width="974" src="https://github.com/BotsBurgh/BOTSBURGH-FTC-2024-25/assets/59022059/79c83ac8-5bf8-4309-82b1-a0712713fb5e">
