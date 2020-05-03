The game is built with Unity, so the easiest way to extract assets from the unity bundle files is using [AssetStudio](https://github.com/Perfare/AssetStudio/releases)

However, I could not find every asset I wanted to within here. 

It seems like the game uses some sort of dynamic asset updating feature, where it downloads assets from their servers, and caches them locally (don't know where). If you extract the text file `ClientConfig-resources.assets` from the asset bundle, you can see the URL that it downloads assets from.

1. Extract `ClientConfig-resources.assets`, and look at the `AssetBundleUrl` field. Currently, it is `https://starbornemedia.blob.core.windows.net/asset-bundles/live/`
2. Throughout the decompiled game code, you will see references to method calls such as:
```
UnitAssets.GetObject<Material>("ships_models", UnitAssets.HarvestMat(type), delegate(Material mat)
			{
				this._unitMaterial = new Material(mat);
				this.SetData();
			}, this);
```
`"ships_models"`, is the asset bundle name, and you can download it from the URL `${ASSET_BUNDLE_URL}/Windows/${ASSET_BUNDLE_NAME}`. So, `https://starbornemedia.blob.core.windows.net/asset-bundles/live/Windows/ships_models`.


So far, the asset bundle names I know of are:

- Ship models/textures: `ships_models`
- Ship artwork: `ships`
- Building icons: `building_queue`
- Station icons: `station_icons`
- Cards: `cards`
- Faction icons: `factionicons`
- Cache artwork: `caches`
- Outpost artwork: `outposts`
- Avatar stuff: `avatar_backgrounds`, `avatar_uvs`, `avatar_portraits`, `avatar_temp`
- Misc/Idk: `sector_icons`, `game_progress`, `game_event_backgrounds`, `daily_challenge`, `wiki`, `bundles`, `platoffer`, `offerbundles`, `officers`


Once you download the asset bundle file, you can open it up in AssetStudio.


