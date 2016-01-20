## Armour Textures

BlockLauncher offers support for custom armour textures: here's how it works. (yeah I know it's kinda sketchy)

```
#define BL_ITEMS_EXPANDED_COUNT 4096

extern "C" {
extern std::array<mce::TexturePtr*, BL_ITEMS_EXPANDED_COUNT> bl_armorRenders;
}

bl_armorRenders[myCustomArmor->itemId] = new mce::TexturePtr(minecraft->getTextures(), "path/to/texture.png");
myCustomArmor->renderType = 42;
```

If you need a header for TexturePtr:

```
#pragma once
#include <string>
class TextureGroup;
namespace mce {
class TexturePtr {
public:
	char filler[0x8]; // 0
	std::string textureName;
	TexturePtr();
	TexturePtr(TextureGroup&, std::string const&);
	TexturePtr(TexturePtr&&);
	~TexturePtr();
	TexturePtr& operator=(TexturePtr&&);
	static TexturePtr NONE;
};
}; // namespace mce
```