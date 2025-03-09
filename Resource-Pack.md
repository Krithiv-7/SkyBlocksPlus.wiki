# SkyBlocks+ Resource Packs Guide

*Last updated: 2025-03-09 14:41:19 by Krithiv-7*

This guide helps you enhance your SkyBlocks+ experience with resource packs specifically designed for Hypixel SkyBlock.

## Included Resource Packs

SkyBlocks+ comes with the following resource packs pre-installed:

### FurfSky Reborn

The most popular resource pack for Hypixel SkyBlock, featuring custom textures for nearly all SkyBlock items.

- **Features**: High-quality item textures, custom GUI elements, animated textures
- **Resolution**: 16x (Minecraft default)
- **Discord**: [FurfSky Reborn Community](https://discord.gg/fsr)
- **Status**: Pre-installed with SkyBlocks+

### Hypixel+

A clean, minimalist resource pack that enhances the vanilla Hypixel experience.

- **Features**: Redesigned UI elements, cleaner inventory display, enhanced block textures
- **Resolution**: 16x (Minecraft default)
- **Status**: Pre-installed with SkyBlocks+

### Vanilla+ SkyBlock

A resource pack that provides subtle improvements while maintaining the vanilla Minecraft feel.

- **Features**: Subtle improvements to SkyBlock items while maintaining vanilla style
- **Resolution**: 16x (Minecraft default)
- **Status**: Pre-installed with SkyBlocks+
- **Version**: v1.441
- **Forum**: [Vanilla+ SkyBlock Forum Post](https://hypixel.net/threads/vanilla-skyblock.2147652/)
- **Source**: [Vanilla+ SkyBlock R.P. on GitHub](https://github.com/Krithiv-7/SkyBlocksPlus/blob/main/Vanilla%2B%20SkyBlock%20R.P.%20v1.441.zip)

## Installation Guide for Additional Packs

### Manual Installation

1. Download your chosen resource pack(s) from trusted sources
2. Navigate to your Minecraft directory:
   - Windows: `%appdata%\.minecraft\resourcepacks`
   - macOS: `~/Library/Application Support/minecraft/resourcepacks`
   - Linux: `~/.minecraft/resourcepacks`
3. Place the downloaded `.zip` file into the resourcepacks folder (do not extract)
4. Launch Minecraft with SkyBlocks+
5. Click on "Options" → "Resource Packs"
6. Move your chosen pack(s) to the right side of the screen
7. Click "Done" to apply changes

## Layering Multiple Resource Packs

You can combine multiple resource packs to create a customized experience:

1. Place all desired packs on the right side in the resource pack menu
2. Arrange them in order of priority (higher = higher priority)
3. Packs higher in the list will override textures from packs lower in the list

## Optimizing Resource Pack Performance

If you experience performance issues when using resource packs:

1. Open video settings (Options → Video Settings)
2. Adjust Mipmap Levels, Details, and Animations settings
3. If using OptiFine, explore additional performance options in the Quality and Performance menus
4. Consider using lower-resolution versions of packs if available

## Custom Texture Adjustments

### Item Texture Priority

SkyBlocks+ allows you to customize which resource pack textures take priority:

1. Open NEU configuration (`/neu`)
2. Navigate to "Custom Textures" → "Resource Pack Priority"
3. Arrange resource packs in your preferred order

### Disabling Specific Textures

If you prefer to use vanilla textures for certain items:

1. Open NEU configuration (`/neu`)
2. Navigate to "Custom Textures" → "Texture Settings"
3. Toggle off specific texture categories you wish to keep vanilla

## Troubleshooting

### Missing Textures

If items appear with purple/black checkerboard patterns:

1. Verify the resource pack is properly installed
2. Check if the pack is compatible with your Minecraft version
3. Try moving the pack higher in the priority list
4. Reload textures with F3+T

### Performance Issues

If you experience lag or stuttering:

1. Reduce the number of active resource packs
2. Lower your Minecraft video settings
3. Allocate more RAM to Minecraft if your system has available memory
4. Try disabling animated textures in OptiFine settings

### NEU Integration Issues

If NEU custom textures aren't working:

1. Open NEU settings (`/neu`)
2. Go to "Custom Textures"
3. Make sure "Custom Textures" is enabled
4. Try toggling "Use NEU Item Textures" on/off
5. Run `/neuupdate` to refresh texture data

## Creating Your Own Textures

Advanced users can create their own textures:

1. Explore the NEU custom texture folder (`.minecraft/config/notenoughupdates/repo/items`)
2. Create textures following the `16x16` or `32x32` format
3. Place custom textures in the appropriate NEU directories
4. Use `/neuupdate` to apply your changes

---

For additional help with resource packs, join our [Discord community](https://discord.gg/uuSYkzahBj).