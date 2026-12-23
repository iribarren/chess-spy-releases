# Third-party notices

ChessSpy bundles or depends on the following third-party software.

## cbvault

ChessSpy uses cbvault to read ChessBase `.2cbh` databases. The packaged builds
include a cbvault executable. cbvault is licensed under the MIT License.

Repository: https://github.com/itshak/cbvault

```text
MIT License

Copyright (c) 2026 cbvault Contributors

Permission is hereby granted, free of charge, to any person obtaining a copy
of this software and associated documentation files (the "Software"), to deal
in the Software without restriction, including without limitation the rights
to use, copy, modify, merge, publish, distribute, sublicense, and/or sell
copies of the Software, and to permit persons to whom the Software is
furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in all
copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR
IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY,
FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE
AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER
LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM,
OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE
SOFTWARE.
```

## Qt for Python (PySide6)

The desktop user interface uses PySide6 and the Qt libraries. PySide6 and Qt are
available under the LGPLv3 and commercial licenses. ChessSpy uses them
dynamically, as required by the LGPL.

- https://www.qt.io/qt-licensing
- https://pypi.org/project/PySide6/

## Data sources

ChessSpy downloads public data from info64.org, Chess-Results, The Week in
Chess, ChessBase Players (optional) and ratings.fide.com. Those services have
their own terms and robots.txt rules. The info64 tournament download and the
other standard sources are used with a request delay. info64 player search and
ChessBase Players are off by default, because the robots.txt of those sites
disallows them; they only run if the user turns them on. ChessSpy does not bypass
authentication or paywalls and does not redistribute the downloaded data as a
service.

## Python packages

ChessSpy depends on python-chess, httpx, BeautifulSoup4, platformdirs and
tomli-w. Their licenses are listed in their respective distributions and in the
source repository's `pyproject.toml`. The packaged application includes these
packages in compiled or source form; their license files are part of the Python
distribution metadata inside the application folder.
