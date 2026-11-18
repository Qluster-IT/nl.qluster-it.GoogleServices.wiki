# BLL coding

[Home](Home) · [Flow examples](Flow-Examples) · [Flows](Flows)

Better Logic Library (BLL) can replace expressions inside supported text
fields with their results. For example, it can add today's date to an
announcement without a separate formatting Flow.

## Before you start

To use BLL features, install [Better Logic Library](https://homey.app/a/net.i-dev.betterlogic/)
alongside Google Services. It is not required for plain text. First make a plain-text
[announcement](Flow-Examples#play-an-announcement) or
[translation](Flow-Examples#translate-a-message) work. BLL does not configure
Google credentials, generate a voice, or play the audio for you.

## Supported fields

- **Text** in the cloud Text-to-Speech actions and conditions.
- **Text** in the Non-Cloud Text-to-Speech actions.
- **Text** in the Google Translate actions, including the token-returning
  Advanced Flow version.

The **Translate** condition and **YouTube search** cards currently pass their
text directly rather than evaluating BLL expressions. Maps endpoints, voice,
language, speed, pitch and volume are not BLL text fields.
Use ordinary values in those inputs.

## Speak the current time

![The date expression in speech Text is evaluated before generating the audio URL](https://raw.githubusercontent.com/wiki/Qluster-IT/nl.qluster-it.GoogleServices/images/bll-time.svg)

*Illustration: in a working speech Flow only the Text changes; the Url still goes to your player.*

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

![BLL evaluates the time in Text before Translate returns its Translation token](https://raw.githubusercontent.com/wiki/Qluster-IT/nl.qluster-it.GoogleServices/images/bll-translate.svg)

*Illustration: use a Translate action to evaluate the expression. Its Translation output contains the result.*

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
