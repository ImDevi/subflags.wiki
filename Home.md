subflags wiki 🚩
-----------------------------------
**subflags** is a collection of custom flag emojis that you won't find in the standard UNICODE set. These emojis are actually PNGs coded to function like text symbols and they can all be used on any website as long as it contains one specific line of code.

How to install subflags? 📦
-----------------------------------
To install subflags functionality, add the following line at the very beginning or very end of your HTML source code:

- `<script src="https://imdevi.github.io/subflags/subflags.js"></script>`

How to use the custom flags? 🏴
-----------------------------------
All custom flags are _summoned_ by flag codes, enclosed in percentage signs (**%**). For example, if your website has **%XX%** written somewhere, that sequence will turn into a custom flag defined by the code between the percentage signs.

### Example 1: %XXYY%
The first two letters of the flag code (XX in example) signify a flag category. The next few letters (YY in example, could be more than two) signify the specific flag from that category.

### Example 2: %pt30%
This code will return the flag of Madeira, Portugal. The category is PT (for Portuguese-related flags), and the specific flag is 30, which is the ISO 3166-2 code for Madeira. Most of these flag codes and category codes simply use the corresponding ISO codes for countries and subdivisions.

### Example 3: %yypro%
This code will return the Progress Flag of the LGBT community. The YY category is a special non-national category of flags, specifically pride flags. PRO is an abbreviation of "progress."

### Example 3: %mq+%
This code will return the current official flag of Martinique. The category is MQ (for Martinique-related flags), and the flag code is a plus (+). **All the + codes are alternative versions of flags existing in the UNICODE set.** The UNICODE version of the Martinican flag is deprecated by the local people and is considered outdated, therefore subflags provides the current official flag as an alternative. The same applies to other nations that have outdated flag emojis on certain platforms, such as Syria. Two plusses (++) represent another alternative version of a flag.

You can find all of the flag codes in this GitHub repository, in the folder "Flags."

FAQ ❓
-----------------------------------
_Do these emojis work on mobile?_
- Yes, but they will display as the same images regardless of the platform, therefore they may not match your phone's flag emoji style.

_Will X flag be added?_
- As long as your desired flag is not offensive, illegal or highly controversial and can be found on one of the source websites (see _README_), sure.

Technical ⚙️
-----------------------------------
- Flag image size: 200x200 pixels, incl. vertical margin
