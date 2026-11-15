# BLL coding

[Home](Home) · [Flow examples](Flow-Examples) · [Flows](Flows)

Better Logic Library (BLL) can replace expressions inside supported text
fields with their results. For example, it can add today's date to an
announcement without a separate formatting Flow.

## Before you start

Install [Better Logic Library](https://homey.app/a/net.i-dev.betterlogic/)
alongside Google Services. First make a plain-text
[announcement](Flow-Examples#play-an-announcement) or
[translation](Flow-Examples#translate-a-message) work. BLL does not configure
Google credentials, generate a voice, or play the audio for you.

## Supported fields

- **Text** in the cloud Text-to-Speech actions and conditions.
- **Text** in the Non-Cloud Text-to-Speech actions.
- **Text** in the Google Translate actions, including the token-returning
  Advanced Flow version.

The **Translate** condition and **YouTube search** cards currently pass their
text directly rather than evaluating BLL expressions. Voice, language,
speed, pitch and volume selectors are not general-purpose BLL text fields.
Use ordinary values in those inputs.

## Speak the current time

1. Open the speech action in your working announcement Flow.
2. Replace its **Text** with:

   ```text
   The time is {[date("HH:mm")]}.
   ```

3. Run the Flow. The generated speech should contain the current clock time
   rather than the expression.
4. Check that your player receives and plays the generated URL as before.

Put expressions between `{[` and `]}`; keep the surrounding sentence outside
them. Formatting follows the locale used by the speech device or selected
voice. Selecting a different voice does not translate your surrounding
sentence.

Non-Cloud speech has a 200-character limit checked both before and after
expression evaluation. Keep test messages short.

## Translate dynamic text

Use an action from [Google Translate Flowcards](Device-Google-Translate-Flowcards),
not its Translate condition. A supported Text input can contain:

```text
The time is {[date("HH:mm")]}.
```

BLL first inserts the time, then Google translates the resulting sentence.
Choose suitable source and target languages and check the **Translation**
output or updated device value.

## If the expression appears as text

Check that BLL is installed and running, the input is listed above, and the
brackets and expression are correct. Test with `Hello` first to separate
speech or translation problems from expression problems.

See [BLL coding and examples](https://github.com/Qluster-IT/nl.qluster-it.BetterLogicLibrary/wiki/BLL-Coding)
for syntax, and the [Google Services integration examples](https://github.com/Qluster-IT/nl.qluster-it.BetterLogicLibrary/wiki/App-Google-Services)
for date announcements and other ideas. Do not put passwords or other private
information in speech text.
