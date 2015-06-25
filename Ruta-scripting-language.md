### Ruta scripting language

Sherlok uses the Ruta scripting language, whose goal is to enable rapid development of text processing applications.

TODO give an introductory example

TODO list the most common Ruta keywords

To learn more about the Ruta scripting language, see https://uima.apache.org/d/ruta-current/tools.ruta.book.html

### Local Resources

Local resources are stored in `config/resources/`. For example, the script below will resolve to `config/resources/countries.txt`.

    WORDLIST CountriesList = 'countries.txt';