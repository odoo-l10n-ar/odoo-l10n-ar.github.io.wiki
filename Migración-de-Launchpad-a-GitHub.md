Convierte todo el repositorio de launchpad en uno git

    cd [Working Directory]
    bzr branch lp:~cristian-rocha/openerp-l10n-ar-localization/8.0 bzr_l10n_ar
    git init l10n_ar
    cd l10n_ar
    bzr fast-export --plain ..\bzr_l10n_ar | git fast-import
    git reset --hard

Ahora para romper el repositorio git en varios...

En el directorio padre:

    for r in *; do git subtree split -P $r -b $r; done

Esto crea en cada directorio un nuevo branch con solo información de ese directorio.

Ahora en un directorio de trabajo, donde queremos dejar todos los módulos hacemos:

    cd [Working Directory]
    BIGREPO=[Big Repository]
    BIGREPO=$(readlink -f $BIGREPO)
    for i in $BIGREPO/*; do
        R=$(basename $i)
        mkdir $R
        pushd $R
        git init
        git pull $BIGREPO $R
        popd
    done

Esto va a crear un repositorio para cada módulo.

    cd [Working Directory]
    GITUSER=[GITHUB USER]
    echo Password:
    read -s GITPASS
    for i in *; do
        curl -u "$GITUSER:$GITPASS" https://api.github.com/user/repos -d "{'name':'$i'}"
        pushd $i
        git remote add origin git@github.com:$GITUSER/$i.git
        git push origin master
        popd
    done
