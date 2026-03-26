VoiceCast creates a `VoiceCast.json` config file inside the plugin data folder.

The default configuration looks like this:

```json
{
  "Mode": "Native",
  "Web": {
    "Enabled": false,
    "BindHost": "0.0.0.0",
    "Port": 3010,
    "PublicBaseUrl": "http://127.0.0.1:3010"
  },
  "Native": {
    "Enabled": true,
    "UseHytaleVoiceStream": true,
    "RequireHoldInteractionType": "",
    "MaxCastsPerWindow": 10,
    "CastWindowMs": 5000,
    "Language": "en",
    "MinConfidence": 0.5,
    "MaxUtteranceMs": 4500,
    "UtteranceSilenceMs": 650,
    "DebugLogPackets": false,
    "Vosk": {
      "Enabled": true,
      "AutoDownload": true,
      "ModelUrl": "",
      "ModelPath": "vosk/model",
      "SampleRate": 16000,
      "WorkerThreads": 2,
      "AllowFuzzyMatch": true,
      "MaxTextChars": 160,
      "ConnectTimeoutMs": 20000,
      "DownloadTimeoutSeconds": 1200
    }
  }
}
````

---

## Changing the language only

If all you want is to change the recognition language, you usually only need to touch a very small part of the config.

### The field you care about

Inside `Native`:

```json
"Language": "en"
```

This controls the language used by the **native recognizer**.

### Languages with built-in auto-download support
VoiceCast currently has built-in automatic model mapping for the following language codes:

* `en`
* `es`
* `fr`
* `de`
* `it`
* `e-in` (Indian English)
* `ru`
* `pt` *(Doesn't work right now)*
* `tr` *(Doesn't work right now)*
* `vn`
* `nl`
* `ca`
* `jp`
* `ko`

> I plan to add proper support for `pt` and `tr` in the future. If you are interested in using one of those languages right now, feel free to message me.

If you use one of those language codes and keep:

* `"AutoDownload": true`
* `"ModelUrl": ""`

VoiceCast will automatically download the recommended small Vosk model for that language.

### English

For English, leave it as:

```json
"Language": "en"
```

This is the default setup.

### Spanish

For Spanish, change it to:

```json
"Language": "es"
```

Then restart the server.

### Example: change to Spanish

```json
{
  "Mode": "Native",
  "Web": {
    "Enabled": false,
    "BindHost": "0.0.0.0",
    "Port": 3010,
    "PublicBaseUrl": "http://127.0.0.1:3010"
  },
  "Native": {
    "Enabled": true,
    "UseHytaleVoiceStream": true,
    "RequireHoldInteractionType": "",
    "MaxCastsPerWindow": 10,
    "CastWindowMs": 5000,
    "Language": "es",
    "MinConfidence": 0.5,
    "MaxUtteranceMs": 4500,
    "UtteranceSilenceMs": 650,
    "DebugLogPackets": false,
    "Vosk": {
      "Enabled": true,
      "AutoDownload": true,
      "ModelUrl": "",
      "ModelPath": "vosk/model",
      "SampleRate": 16000,
      "WorkerThreads": 2,
      "AllowFuzzyMatch": true,
      "MaxTextChars": 160,
      "ConnectTimeoutMs": 20000,
      "DownloadTimeoutSeconds": 1200
    }
  }
}
```

### If your language is not in the built-in list

If your language code is not one of the built-in options above, VoiceCast will fall back to the default English model unless you provide your own model URL.

In that case, you should set:

* `Language` to the language code you want to use
* `Vosk.ModelUrl` to the official Vosk model zip you want VoiceCast to download

You can find available models here: [Vosk Models](https://alphacephei.com/vosk/models)

### Example: custom language not included in the default list

```json
{
  "Mode": "Native",
  "Web": {
    "Enabled": false,
    "BindHost": "0.0.0.0",
    "Port": 3010,
    "PublicBaseUrl": "http://127.0.0.1:3010"
  },
  "Native": {
    "Enabled": true,
    "UseHytaleVoiceStream": true,
    "RequireHoldInteractionType": "",
    "MaxCastsPerWindow": 10,
    "CastWindowMs": 5000,
    "Language": "pl",
    "MinConfidence": 0.5,
    "MaxUtteranceMs": 4500,
    "UtteranceSilenceMs": 650,
    "DebugLogPackets": false,
    "Vosk": {
      "Enabled": true,
      "AutoDownload": true,
      "ModelUrl": "https://alphacephei.com/vosk/models/your-model.zip",
      "ModelPath": "vosk/model",
      "SampleRate": 16000,
      "WorkerThreads": 2,
      "AllowFuzzyMatch": true,
      "MaxTextChars": 160,
      "ConnectTimeoutMs": 20000,
      "DownloadTimeoutSeconds": 1200
    }
  }
}
```

### One more important detail

Changing `Native.Language` affects the **speech recognition model**.

It does **not** limit castables to one language. VoiceCast castables can still contain aliases from multiple languages. After speech is converted to text, VoiceCast will still try to match against all configured aliases.

---

## Advanced / technical configuration

Everything below is for people who want more control over how VoiceCast behaves.

---

## Top-level fields

### `Mode`

Possible values:

* `Native`
* `Web`
* `Both`

What it does:

* `Native` = use native voice recognition
* `Web` = use the browser/web flow
* `Both` = allow both systems

Important detail:

`Mode` alone is not enough.
Each section also has its own `Enabled` field.

So for example:

* `Mode = Both`
* `Web.Enabled = false`
* `Native.Enabled = true`

means only native will actually start.

---

## Web section

The web section controls the optional browser-based voice recognition flow.

### `Web.Enabled`

```json
"Enabled": false
```

Enables or disables the web server.

Default: `false`

If this is `false`, web mode will not start even if `Mode` includes `Web`.

### `Web.BindHost`

```json
"BindHost": "0.0.0.0"
```

The network interface the embedded web server binds to.

Common values:

* `127.0.0.1` = local only
* `0.0.0.0` = all interfaces

Default: `0.0.0.0`

### `Web.Port`

```json
"Port": 3010
```

The port used by the embedded web server.

Default: `3010`

Valid range: greater than `1` and less than `65535`

### `Web.PublicBaseUrl`

```json
"PublicBaseUrl": "http://127.0.0.1:3010"
```

The public base URL used when VoiceCast generates web links.

This should be the URL players can actually open in their browser.

Examples:

* local testing: `http://127.0.0.1:3010`
* LAN testing: `http://192.168.1.50:3010`
* public server: `https://your-domain.com`

---

## Native section

This is the main configuration for the native Hytale voice-chat based recognizer.

### `Native.Enabled`

```json
"Enabled": true
```

Enables or disables native recognition.

Default: `true`

If this is `false`, native mode will not start even if `Mode` includes `Native`.

### `Native.UseHytaleVoiceStream`

```json
"UseHytaleVoiceStream": true
```

Controls whether VoiceCast tries to hook directly into Hytale's voice stream system first.

If enabled and the voice module is present, VoiceCast uses the dedicated voice stream handler.

If that is not available, it falls back to the packet hook automatically.

Default: `true`

### `Native.RequireHoldInteractionType`

```json
"RequireHoldInteractionType": ""
```

Advanced field.

This value is loaded and stored by the config, but in the current code shown here it is not actively used to gate casts yet.

For most users, leave it empty.

Default: `""`

### `Native.MaxCastsPerWindow`

```json
"MaxCastsPerWindow": 10
```

Rate limit: maximum number of successful cast attempts allowed inside the configured time window.

Default: `10`

### `Native.CastWindowMs`

```json
"CastWindowMs": 5000
```

Rate limit window size in milliseconds.

Default: `5000`

Together with `MaxCastsPerWindow`, this forms a sliding-window limiter per player.

Example:

* `MaxCastsPerWindow = 10`
* `CastWindowMs = 5000`

means a player can cast up to 10 times every 5 seconds.

### `Native.Language`

```json
"Language": "en"
```

The recognition language used by the native recognizer.

Default: `en`

This affects:

* which Vosk model is selected/downloaded
* which language value is passed into native recognition

### `Native.MinConfidence`

```json
"MinConfidence": 0.5
```

Minimum confidence required before a recognized phrase can trigger a cast.

Default: `0.5`

Lower values:

* more permissive
* more likely to trigger on uncertain recognition

Higher values:

* stricter
* fewer false positives
* but may miss valid commands more often

### `Native.MaxUtteranceMs`

```json
"MaxUtteranceMs": 4500
```

Maximum length of a buffered utterance in milliseconds before VoiceCast forces it to close and process it.

Default: `4500`

This prevents very long voice input from staying open forever.

### `Native.UtteranceSilenceMs`

```json
"UtteranceSilenceMs": 650
```

How much silence must pass before VoiceCast considers the utterance finished and sends it for recognition.

Default: `650`

Lower values:

* faster response
* may cut speech too early

Higher values:

* more forgiving for pauses
* slightly slower response

### `Native.DebugLogPackets`

```json
"DebugLogPackets": false
```

Enables extra native recognition logging.

Default: `false`

Useful for debugging:

* incoming voice packets
* utterance flushes
* raw STT results
* mapped spell IDs
* final confidence values

Recommended only while testing.

---

## Native.Vosk section

These fields control the offline Vosk recognizer.

### `Native.Vosk.Enabled`

```json
"Enabled": true
```

Enables or disables Vosk.

Default: `true`

If this is `false`, native mode still starts, but the recognizer stays inactive and will not actually recognize speech.

### `Native.Vosk.AutoDownload`

```json
"AutoDownload": true
```

If enabled, VoiceCast automatically downloads the model when the target model directory is not ready.

Default: `true`

### `Native.Vosk.ModelUrl`

```json
"ModelUrl": ""
```

Optional override URL for the Vosk model zip.

If empty, VoiceCast uses its built-in language-to-model mapping.

Use this when:

* you want a different model than the default one
* you want a language that is not mapped automatically
* you want a larger or custom model

Example:

```json
"ModelUrl": "https://alphacephei.com/vosk/models/vosk-model-small-en-us-0.15.zip"
```

### `Native.Vosk.ModelPath`

```json
"ModelPath": "vosk/model"
```

Path to the model directory.

Default: `vosk/model`

Important behavior:

* if this points to a base directory, VoiceCast may append a language subfolder
* if this already points directly to a valid Vosk model folder containing `am` and `conf`, it is used as-is

It can be:

* relative to the plugin data folder
* or absolute

### `Native.Vosk.SampleRate`

```json
"SampleRate": 16000
```

Target sample rate used for recognition.

Default: `16000`

VoiceCast decodes incoming Opus voice data and resamples it to this rate for Vosk.

For most users, leave this at `16000`.

### `Native.Vosk.WorkerThreads`

```json
"WorkerThreads": 2
```

Number of worker threads used for Vosk recognition jobs.

Default: `2`

Higher values may help if many players are speaking often, but will use more CPU.

### `Native.Vosk.AllowFuzzyMatch`

```json
"AllowFuzzyMatch": true
```

Enables fuzzy alias matching after speech is recognized.

Default: `true`

When enabled, VoiceCast can still map recognized text to a castable even if it is not a perfect exact match.

This helps with:

* slight recognition mistakes
* small wording differences
* imperfect pronunciation

If you want stricter matching, disable it.

### `Native.Vosk.MaxTextChars`

```json
"MaxTextChars": 160
```

Maximum number of recognized text characters kept after speech-to-text.

Default: `160`

This mostly acts as a safety limit.

### `Native.Vosk.ConnectTimeoutMs`

```json
"ConnectTimeoutMs": 20000
```

HTTP connection timeout used when downloading a model.

Default: `20000`

### `Native.Vosk.DownloadTimeoutSeconds`

```json
"DownloadTimeoutSeconds": 1200
```

Maximum total download timeout for the model download.

Default: `1200`

This is especially useful for slower connections or large model downloads.

---

## Recommended defaults

For most users, the default native setup is already the recommended one:

* `Mode = Native`
* `Native.Enabled = true`
* `Native.Language = en`
* `Native.Vosk.Enabled = true`
* `Native.Vosk.AutoDownload = true`

---

## Recommended language-only edits

### English

Leave everything as default.

### Spanish

Only change:

```json
"Language": "es"
```

### Other languages

Usually change:

```json
"Language": "your_language_code",
"ModelUrl": "official_vosk_model_zip_url"
```

---

## When should I change technical values?

You usually only need to touch advanced values if:

* recognition feels too strict or too loose
* speech gets cut too early
* casting feels too slow
* you want stricter anti-spam limits
* you want to use a different Vosk model
* you are debugging voice packet behavior

---

## Example: more permissive recognition

```json
"Native": {
  "Enabled": true,
  "UseHytaleVoiceStream": true,
  "RequireHoldInteractionType": "",
  "MaxCastsPerWindow": 10,
  "CastWindowMs": 5000,
  "Language": "en",
  "MinConfidence": 0.4,
  "MaxUtteranceMs": 5000,
  "UtteranceSilenceMs": 800,
  "DebugLogPackets": false,
  "Vosk": {
    "Enabled": true,
    "AutoDownload": true,
    "ModelUrl": "",
    "ModelPath": "vosk/model",
    "SampleRate": 16000,
    "WorkerThreads": 2,
    "AllowFuzzyMatch": true,
    "MaxTextChars": 160,
    "ConnectTimeoutMs": 20000,
    "DownloadTimeoutSeconds": 1200
  }
}
```

This makes VoiceCast:

* accept slightly lower confidence
* wait a little longer before closing an utterance
* allow more natural pauses

---

## Example: stricter recognition

```json
"Native": {
  "Enabled": true,
  "UseHytaleVoiceStream": true,
  "RequireHoldInteractionType": "",
  "MaxCastsPerWindow": 10,
  "CastWindowMs": 5000,
  "Language": "en",
  "MinConfidence": 0.7,
  "MaxUtteranceMs": 3500,
  "UtteranceSilenceMs": 450,
  "DebugLogPackets": false,
  "Vosk": {
    "Enabled": true,
    "AutoDownload": true,
    "ModelUrl": "",
    "ModelPath": "vosk/model",
    "SampleRate": 16000,
    "WorkerThreads": 2,
    "AllowFuzzyMatch": false,
    "MaxTextChars": 160,
    "ConnectTimeoutMs": 20000,
    "DownloadTimeoutSeconds": 1200
  }
}
```

This setup is more strict, but may miss more real commands.

---

## Final note

If you only want to change the language, do not worry about the advanced fields.
For most people, changing `Native.Language` is enough.
