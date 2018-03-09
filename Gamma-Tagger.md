Setup:

on gpvm machines:

    source /grid/fermiapp/products/uboone/setup_uboone.sh
    setup uboonecode  v06_26_01_11 -q e10:prof
    
setup local v06_26_01_11 repository.
1st time: '

    cd srcs/uboonecode/uboone/
    git clone https://github.com/davidc1/GammaCatcher
    cd GammaCatacher
    git checkout develop
    emacs ../CMakeLists.txt
    add line: add_subdirectory(GammaCatcher)
