Sometimes when dealing with [aiMaterial::GetTexture](http://www.assimp.org/lib_html/structai_material.html#afe7ebb4cdead2e8b5b8db20ec69216fc) function, you may retrieve **path** result values like these:

_*0<br>_
_*1<br>_
_*2<br>_

When you have similar results (an asterisk followed by a number), it means the texture referenced on this slot is an embedded texture. In C/C++, you can use [atoi](http://www.cplusplus.com/reference/cstdlib/atoi/) function on the second **path** character pointer to convert this result to an integer, and then use this integer to access the referenced embedded texture on [aiScene::mTextures](http://www.assimp.org/lib_html/structai_scene.html#ad9fdfe4d686455ba019696063c406917) array.