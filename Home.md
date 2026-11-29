Welcome to the GloriousRepublicModLoader wiki!

This is mostly notes for now until i have time to order everything.

---- Linux/Proton Startup 
WINEDLLOVERRIDES="grml_runtime=n,b" gamemoderun bash -c 'c=("$@"); c[-1]="$PWD/GloriousRepublicModLoader.exe"; exec "${c[@]}"' _ %command%