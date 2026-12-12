# Crops & Farming

Vincere has 24 custom crops on top of the vanilla ones, and every crop cares about climate. Grow things where they belong and they grow fast and yield more; grow them in the wrong place and they crawl, or don't grow at all.

## Climate

The map is a scale Earth, so how far north or south you are (your Z coordinate) decides your climate band. Type `/climate` anywhere to see your band, the land's owner and every crop ranked for that spot.

| Band | North (Z) | South (Z) |
| --- | --- | --- |
| Tropical | -4,812 to 1 | 1 to 4,814 |
| Subtropical | -7,167 to -4,812 | 4,814 to 7,169 |
| Temperate | -11,263 to -7,167 | 7,169 to 11,265 |
| Cold | -13,618 to -11,263 | 11,265 to 13,620 |
| Polar | beyond -13,618 | beyond 13,620 |

Negative Z is north of the equator, positive Z is south. Snowy biomes always count as polar.

High ground (above Y 110) counts one band colder. Biomes also decide whether land is wet, normal or dry.

## How fast crops grow

| Climate for the crop | Growth speed |
| --- | --- |
| Ideal | 1.5x, plus 1 extra harvest |
| OK | 1.0x |
| Poor | 0.3x |
| Never | does not grow |

- Crops need light level 9 or more.
- Dry (unwatered) farmland grows at 0.5x.
- Crops keep growing while you're away, catching up for up to 6 hours when the area loads.
- Storms passing over land water crops and push them along a stage.
- Bone meal speeds a crop up; fish bones grow it two whole stages.
- Farmland under custom crops can't be trampled.

## Planting and harvesting

Plant seeds on farmland like any crop. Right-click a ripe crop to harvest it: annual crops replant themselves from their own seeds, and trees and vines (marked **Regrows**) drop back a stage and fruit again. Left-click to dig a crop up.

Breaking grass sometimes drops seeds that grow well where you are. A Soil Test Kit (Advanced Machine Table) shows a spot's climate and soil on right-click.

## Custom crops

| Crop | Ideal | OK | Never | Grow time (OK) | After harvest |
| --- | --- | --- | --- | --- | --- |
| **Rice** | Tropical, Subtropical (wet) | Tropical, Subtropical | Cold, Polar (dry) | 16 min | Replant |
| **Banana** | Tropical (wet/normal) | Tropical | Subtropical, Temperate, Cold, Polar | 32 min | Regrows |
| **Coffee** | Tropical, Subtropical, highland | Tropical, Subtropical | Cold, Polar (dry) | 32 min | Regrows |
| **Pineapple** | Tropical | Subtropical | Cold, Polar | 28 min | Replant |
| **Chili Pepper** | Tropical, Subtropical | Temperate | Polar | 20 min | Replant |
| **Cotton** | Subtropical (dry/normal) | Tropical, Temperate | Polar | 24 min | Replant |
| **Olive** | Subtropical (dry) | Subtropical, Temperate | Cold, Polar | 32 min | Regrows |
| **Grape** | Subtropical, Temperate (dry/normal) | Subtropical, Temperate, Tropical | Polar | 28 min | Regrows |
| **Orange** | Subtropical | Tropical | Cold, Polar | 32 min | Regrows |
| **Lemon** | Subtropical | Tropical | Cold, Polar | 32 min | Regrows |
| **Date Palm** | Tropical, Subtropical (dry) | Tropical, Subtropical (normal) | Cold, Polar (wet) | 32 min | Regrows |
| **Corn** | Temperate, Subtropical | Tropical, Cold | Polar | 20 min | Replant |
| **Soybean** | Temperate, Subtropical | Tropical | Polar | 20 min | Replant |
| **Tomato** | Temperate, Subtropical | Tropical | Polar | 20 min | Replant |
| **Onion** | Temperate | Subtropical, Cold | Polar | 20 min | Replant |
| **Garlic** | Temperate | Subtropical, Cold | Polar | 20 min | Replant |
| **Lettuce** | Temperate, Cold | Subtropical | - | 16 min | Replant |
| **Barley** | Temperate, Cold | Subtropical | Tropical | 16 min | Replant |
| **Hops** | Temperate, Cold | Subtropical | Tropical | 24 min | Regrows |
| **Rye** | Cold | Temperate, Polar | Tropical | 16 min | Replant |
| **Oats** | Cold | Temperate | Tropical | 16 min | Replant |
| **Cabbage** | Cold, Temperate | Subtropical, Polar | Tropical | 20 min | Replant |
| **Herbs** | anywhere | Subtropical, Temperate | - | 16 min | Replant |
| **Spices** | Tropical | Subtropical | Cold, Polar | 24 min | Replant |

## Vanilla crops

Vanilla crops follow climate too.

| Crop | Ideal | OK | Never |
| --- | --- | --- | --- |
| Wheat | Temperate | Subtropical, Cold, Tropical | - |
| Carrots | Temperate | Subtropical, Cold, Tropical | - |
| Potatoes | Temperate, Cold | Subtropical, Tropical, Polar | - |
| Beetroots | Temperate, Cold | Subtropical, Polar, Tropical | - |
| Sugar Cane | Tropical (wet) | Tropical, Subtropical | Cold, Polar |
| Cocoa | Tropical (wet) | Tropical | Subtropical, Temperate, Cold, Polar |
| Melon | Subtropical, Tropical | Temperate | Polar |
| Pumpkin | Temperate | Subtropical, Cold | - |

## Greenhouses

An Industry Greenhouse grows any crop in any climate from a seed you keep, so with power you can farm anything at home.

## What crops are for

Most crops are ingredients for the Industry kitchen: flour, oil, sugar, salt, sauces and the meals made from them. See [Food & Medicine](#food).
