# Atividade vivencial 3
> Aunos: João Gabriel Fetzer Peter e Thais Martins Oliveira

Este programa foi feito em **linguagem C++** e pode ser compilado em uma IDE como o **VS Code** (com compilador instalado).
No seu computador (VS Code ou outro editor):
1. Compile o código através do comando `g++ AV3.cpp stb_image.cpp gl_utils.cpp glfw3dll.a -I ".\include" -L "." -L ".\lib" -lOpenGL32 -lglew32 -lglfw3 -lm -o <nome do executável>`
2. Abra o executável gerado

> [!TIP]
> Para facilitar a compilação, foi criado o `run.bat`, para usá-lo, basta escolher o arquivo do projeto e o nome do executável que será gerado, dessa forma (estando na pasta raiz do projeto): `.\run.bat .\AV3.cpp <nome do executável>`.\
Ao rodar esse comando, a compilação será feita e o executável será aberto automaticamente.