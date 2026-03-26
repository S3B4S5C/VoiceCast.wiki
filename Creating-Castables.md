This page explains how to create **voice-castable interactions** in your mod using **VoiceCast**.

The basic idea is simple:

1. Create the `RootInteraction` you want to trigger by voice
2. Create a `VoiceCastCastable` asset
3. Configure its aliases, required item, and optional item consumption

---

## Before you start

Before creating a castable, make sure you already have the `RootInteraction` you want to trigger.

VoiceCast does **not** replace your interaction logic.  
It simply listens for voice commands and triggers the `RootInteraction` you configured.

---

## Creating a VoiceCastCastable

Inside your mod, open the **AssetEditor** and create a new asset of type:

`VoiceCastCastable`

<img width="558" height="460" alt="image" src="https://github.com/user-attachments/assets/15e38567-b961-4251-a634-a6c5f17a00b4" />

Once created, you will see the castable configuration.

A castable has **4 main fields**:

- `RootInteraction`
- `Languages`
- `Required Item` *(optional)*
- `Consumed Item` *(optional, only if a required item is set)*

---

## 1) RootInteraction

This field is a reference to the `RootInteraction` that VoiceCast should execute when the voice command is recognized.

Just select the interaction you want to trigger.

---

## 2) Languages

This field contains the list of voice aliases that can activate the castable.

You can add one or more language entries.

### How to add a language entry

1. Add a new item to the `Languages` list
2. Click **Create Embedded**
3. Set the type to `Language`

Inside each `Language` entry, you will see:

- `LanguageCode`
- `Values`

### LanguageCode

`LanguageCode` is mainly for your own organization/reference.

At the moment, VoiceCast checks **all configured entries** when matching aliases, even if the server language is something else like `es_es`.

That means you can safely include aliases for multiple languages in the same castable.

### Values

`Values` is the list of words or phrases that can trigger the interaction.

You can add as many as you want.

Recommended usage:

- add the correct command
- add plural/singular variants if needed
- add common mispronunciations
- add multiple languages if helpful

This improves recognition reliability.

---

## 3) Required Item (Optional)

This is a reference to an item that the player must be holding in order to cast the interaction.

If set, the cast will only work when that item is in hand.

If not set, the cast becomes automatic and can trigger regardless of what the player is holding.

### Recommendation

It is strongly recommended to set a required item in most cases.

Why?

If your mod is used together with other mods, unrestricted voice casts may interfere with each other.  
Using a required item helps keep casts tied to the correct tool, weapon, staff, or object.

The main exception is when your mod is designed to be played alone and you intentionally want free voice casting.

---

## 4) Consumed Item (Optional)

This field is only relevant if `Required Item` is set.

It defines how many units of the selected required item will be consumed when the interaction is cast.

For example:

- if `Required Item` is `Rubble_Stone`
- and `Consumed Item` is `1`

then one stone will be consumed every time the player successfully casts the interaction.

---

## Example

The following example casts a projectile interaction with the voice command **"Rock"**, consuming one stone from the player's hand.

<img width="1139" height="712" alt="image" src="https://github.com/user-attachments/assets/20e05d0d-403d-47e6-a250-423a13d4fd71" />

### JSON example

```json
{
  "RootInteraction": "Test_Projectile",
  "RequiredItem": "Rubble_Stone",
  "Languages": [
    {
      "Type": "Language",
      "Values": [
        "Rock",
        "Rocks",
        "Rok",
        "Roc"
      ],
      "LanguageCode": "en_en"
    }
  ],
  "ConsumedItem": 1
}
```

### What this does

* triggers the `Test_Projectile` interaction
* requires the player to be holding `Rubble_Stone`
* consumes `1` `Rubble_Stone` on cast
* recognizes:

  * `Rock`
  * `Rocks`
  * `Rok`
  * `Roc`

This is a good example of including alternate spellings or likely mispronunciations to improve detection.

---

## Recommended workflow

A good workflow for building castables is:

1. Create and test your `RootInteraction` normally
2. Create a `VoiceCastCastable`
3. Link the interaction
4. Add several aliases
5. Add a required item if appropriate
6. Add item consumption if needed
7. Test in-game and expand aliases based on recognition results

---

## Tips

### Use multiple aliases

Speech recognition is rarely perfect.
Adding extra aliases usually improves the experience a lot.

### Include common mispronunciations

This is especially useful for fantasy names, unusual spell names, or words that are easy to mishear.

### Prefer required items for compatibility

If multiple mods use VoiceCast, required items help reduce unintended casts.

### Keep commands easy to pronounce

Short, clear words tend to work better than long or overly complex phrases.