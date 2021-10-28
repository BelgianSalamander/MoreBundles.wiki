# Built-in Items

Although the More Bundles mod provides a way of creating your own bundles it comes with two built-in bundles

## Large Bundle
This is simply the large version of the regular bundle. By default it can hold 256 items.

## Bread Bowl
This item is the outcome of some experimentation with procedural bundle texture generation. The original texture was the result of retexturing a bundle with the colors of bread. It has now become a special bundle with unique (albeit not very useful) mechanics. 

By default the bread bowl can hold 32 items and it's contents are concealed. As usual, items can be placed into the bread bowl but it is harder to remove them. The only two ways of extracting items from this bundle are with the bundle loader (see below) and by eating the bowl which will consume it and release all the items. It also fills 5 hunger notches.

# Built-in Blocks

As of right now there is only a single built-in block, the Bundle Loader.

## Bundle Loader
The bundle loader allows item to be inserted and extracted from bundles with vanilla-esque mechanics.

For a bundle loader to function it must have a bundle placed within it. To achieve this you can either place it in manually by opening its GUI and placing a bundle in the only available slot. A bundle can also be inserted by hoppers through the top face of the block. It is also possible to insert them through the bottom slot but vanilla Minecraft does not provide a way to do so. 

Once the Bundle Loader contains a bundle, items can be inserted into the bundle by inserting them through the side faces of the block

To remove the bundle from the loader, simply extract it through the bottom face. (Top slot works as well, see above). When the bundle loader is powered, this will not extract the bundle but the items contained within the bundle.

### Notes:
* Because the bundle loader is not a full block it can be powered without locking adjacent hoppers
* The bundle loader does not automatically push or pull items so they must be pushed or pulled by other ways (i.e hoppers)

***
Page edited on 28/10/2021