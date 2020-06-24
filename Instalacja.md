## Do pobrania:
- [Git](https://git-scm.com/download/win)
- [VS Code](https://code.visualstudio.com/docs/?dv=win)
- [Ruby](https://github.com/oneclick/rubyinstaller2/releases/download/RubyInstaller-2.5.8-1/rubyinstaller-devkit-2.5.8-1-x64.exe)

## Rejestracja:
- Zakładamy konto na [Github](https://github.com)

## Instalacja:
- Instalujemy GIT (domyślne opcje)
- Instalujemy Ruby
  - akceptujemy wykonanie ```ridk install``` na końcu instalacji i instalujemy domyślne opcje
  - uruchamiamy z menu Start zainstalowane ```MSYS2``` i  wykonujemy polecenia:
    - ```pacman -S msys/make```
    - ```pacman -S mingw-w64-x86_64-gcc```
- Instalujemy VS Code
  - instalujemy dodatek ```github.vscode-pull-request-github``` i logujemy się kontem ```github```
  - naciskamy ```F1``` i wpisujemy ```clone``` - wykonujemy Git: Clone dla ```https://github.com/Weles3Doc/W3Doc.git```
  - uruchamiamy terminal i wpisujemy:
    - ```gem install bundler```
    - ```bundle install```
    - git config --global user.name ```swoje imię i nazwisko```
    - git config --global user.email ```swój mail@e-adm.pl```
    - git config --global credential.helper wincred