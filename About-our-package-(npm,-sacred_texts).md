# Sacred Texts Package

The Sacred Texts package **(@mosque-icu/sacred_texts) **is designed to make it easy for developers to access Hadiths and potentially Quranic verses for their applications. This package builds upon the work of the [Hadith API](https://github.com/fawazahmed0/hadith-api) repository to provide a simple interface for retrieving sacred texts.

## Installation

****__You can install the package using npm:__****


`npm install @mosque-icu/sacred_texts`


 **Usage**


Importing the Package

`import { random, hadith, quran } from '@mosque-icu/sacred_texts';`

## Usage

_**random(options?)**_
The random function allows you to retrieve a random sacred text. It accepts the following optional parameters:

type (string, optional): Specify whether you want a Hadith, Quranic verse, or any of the two (default). Use 'hadith' or 'quran'.
book (string, optional): Provide the name of the book or section you want to retrieve. For example, 'juz1' for a Quranic section or a specific Hadith book name.
section (string, optional): For Quranic verses, you can specify the section, e.g., 'surah 1'. For Hadith, you can provide a specific Hadith number.
language (string, optional): Specify the language of the text you want. If not provided, it will return any available language.

### Example usage:

`const randomText = random({ type: 'hadith', book: 'sahih_bukhari' });`
`console.log(randomText);`


_**hadith(options?)**_
The hadith function allows you to specifically retrieve a Hadith. It accepts the same optional parameters as random.

### Example usage:

javascript
Copy code
`const specificHadith = hadith({ book: 'sahih_muslim', section: 'Book 1, Hadith 1' });`
`console.log(specificHadith);`

_**quran(options?)**_
The quran function allows you to specifically retrieve a Quranic verse. It also accepts the same optional parameters as random.

### Example usage:


`const specificVerse = quran({ section: 'surah 2, verse 255' });`
`console.log(specificVerse);`


**Special Thanks**
We would like to express our gratitude to the [Hadith API](https://github.com/fawazahmed0/hadith-api) repository for providing the foundation for this package.

If you have any questions or encounter issues while using this package, please feel free to [open an issue](https://github.com/your-repo-url/issues) on our** GitHub repository**._ We are here to help!_