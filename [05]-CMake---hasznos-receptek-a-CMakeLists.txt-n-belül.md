# Alapműveletek

## Egy fájl másolása
CMake segítségével lehetőségünk adódik, hogy egy-egy fájl tetszőleges fázisban átmásolhassunk. Pl. a game lefordítását követően:
```CMake
# A "game" lesz a target
add_executable(game main.cpp)

# Fájl másolása
add_custom_command(TARGET game POST_BUILD
    COMMAND ${CMAKE_COMMAND} -E
    copy ${CMAKE_SOURCE_DIR}/story.txt ${CMAKE_CURRENT_BINARY_DIR}
)
```

## Fájlok másolása
Előfordulhat, hogy szeretnénk a lefordított fájlhoz kiegészítő forrásfájlokat hozzámásolni a működéshez (pl. játék esetében a sztorit leíró fájlok). Ehhez segítséget nyújthat az alábbi kódrészlet:
```CMake
# A "game" lesz a target
add_executable(game main.cpp)

# Sztori fájlok kijelölése
set(StoryFiles "story.txt;aux.txt;pl.txt")
# A sztori fájlokon végigiterálás és másolás
foreach(storyfile ${StoryFiles})
    # Iterált fájl másolása
    add_custom_command(TARGET game POST_BUILD
        COMMAND ${CMAKE_COMMAND} -E
        copy ${CMAKE_SOURCE_DIR}/${storyfile} ${CMAKE_CURRENT_BINARY_DIR}
        DEPENDS ${storyfile}
    )
    
endforeach(storyfile)
```