## Offline Mode

If you get the error message `No cached version of [some_plugin]:[some_version] available for offline mode. Disable Gradle 'offline mode' and sync project.`, go to Preferences→Build, Execution, Deployment→Build Tools→Gradle, enable "Offline Work" and click apply, then disable "Offline Work" and click apply again. You may need to do File→Invalidate Caches and Restart.