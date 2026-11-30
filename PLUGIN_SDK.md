# FerOS Plugin SDK (API v1)

Плагин FerOS — это обычный Android APK без root, который объявляет
`BroadcastReceiver` с action `com.feros.plugin.PLUGIN` и метаданными.
FStore находит такие приложения, показывает их в каталоге и умеет ставить.

## 1. Манифест плагина

```xml
<manifest xmlns:android="http://schemas.android.com/apk/res/android"
    package="com.example.ferosplugin">
    <application>
        <receiver android:name=".PluginReceiver" android:exported="true">
            <intent-filter>
                <action android:name="com.feros.plugin.PLUGIN" />
            </intent-filter>
            <meta-data android:name="feros_plugin_name" android:value="Мой плагин" />
            <meta-data android:name="feros_plugin_version" android:value="1.0" />
            <meta-data android:name="feros_plugin_description"
                       android:value="Что делает плагин" />
            <meta-data android:name="feros_plugin_api" android:value="1" />
        </receiver>
    </application>
</manifest>
```

Обязательные метаданные: `feros_plugin_name`, `feros_plugin_version`,
`feros_plugin_description`, `feros_plugin_api`.

## 2. Точка входа

Хост (FStore) рассылает broadcast `com.feros.plugin.PLUGIN` с extra:

| Extra | Тип | Описание |
|---|---|---|
| `feros_action` | String | `ping`, `init`, `event` |
| `feros_event` | String | имя события для `event` |

Плагин может ответить broadcast'ом `com.feros.plugin.RESPONSE` с extras
`feros_plugin_id`, `feros_result`.

```java
public class PluginReceiver extends BroadcastReceiver {
    @Override public void onReceive(Context c, Intent i) {
        String a = i.getStringExtra("feros_action");
        if ("ping".equals(a)) {
            Intent r = new Intent("com.feros.plugin.RESPONSE");
            r.putExtra("feros_plugin_id", "com.example.ferosplugin");
            r.putExtra("feros_result", "alive");
            c.sendBroadcast(r);
        }
    }
}
```

## 3. Публикация

1. Собери release APK (подпись любая — плагины не требуют platform key).
2. Добавь запись в `plugins.json` репозитория `fere228Github/FerOS-Plugins`:

```json
{
  "name": "Мой плагин",
  "id": "com.example.ferosplugin",
  "version": "1.0",
  "description": "Что делает",
  "author": "nickname",
  "filename": "MyPlugin.apk",
  "url": "https://github.com/fere228Github/FerOS-Plugins/releases/download/v1/MyPlugin.apk",
  "min_api": 1
}
```

3. Пришли PR или upload APK в Release `v1` — после проверки запись попадёт в каталог FStore.

## 4. Где хранятся плагины

- **Каталог (где все видят)**: `https://github.com/fere228Github/FerOS-Plugins`
  — `plugins.json` + APK как release-assets (аналог FerOS-Apps).
- **Установленные**: обычный `/data/app` Android (как любое приложение),
  без root и без системных прав.
- **Кэш каталога**: во внутренней памяти FStore.

## 5. Правила

- Плагин не должен требовать root или изменять system-разделы.
- API версия 1; несовместимые плагины FStore не показывает.
- Каждый плагин — отдельный репозиторий/папка и отдельный релиз.
