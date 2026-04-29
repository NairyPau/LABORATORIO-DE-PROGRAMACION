<!-- verificar version de git -->
git --version

<!-- -->
git config --global user.name "Nair y Pau"
git config --global use.email "Delgadonairsofia@gmail.com"
<!--verificar la configuracion-->
git config --list

<!-- inicializar repositorio local -->
git init

<!-- verificar estado de repo -->
git status

<!-- para agregar 1 archivo-->
git add  NOM_DEL_ARCHIVO

<!-- para agregar todos los archivos -->
git add . 

<!-- descripcion del commit -->
git commit -m "Descripcion del commit"


<!-- ver los comit realizados -->
git log

<!-- para salir de la letra -->
Apretar la letra Q

<!-- cambia el nombre de la rama -->
git branch -M main

<!-- agrego como rama principal de github -->
git remote add origin https://github.com/NairyPau/LABORATORIO-DE-PROGRAMACION.git

<!-- lo subo a github -->
git push -u origin main