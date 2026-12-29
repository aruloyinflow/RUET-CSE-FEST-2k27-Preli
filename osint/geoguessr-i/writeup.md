# Geoguessr I

**Category:** OSINT · **Author:** STAR_LORD

**Provided:** A 360° image of a coastal location and a web page to submit a map pin

**Goal:** Find the exact location and place the pin on it

## Challenge Overview
This is a GeoGuessr-style challenge with this description:
  The classic game.
  I give you picture, you find the EXACT LOCATION.
  Sounds fun, right?

We get a 360° image of a seaside location and must drop a pin on the matching spot on a map. If
the pin is close enough, the server returns the flag in an alert box.

Flag format: RUETCTF{...}.
![The challenge card, with the task boxed in red.](figure-1.png)

*The challenge card, with the task boxed in red.*

## Analysing the Challenge
![The given image, with the distant tall tree boxed in red.](figure-2.png)

*The given image, with the distant tall tree boxed in red.*

Key observations from the image:

• Terrain: a flat, weathered grey coral-rock platform with pitted, eroded holes, typical of an
  exposed reef shelf at low tide.

• Vegetation: dense, low green scrub along the right-hand shore, and a low, tree-covered island
  across the water.

• Landmark: one tall, lone tree on the distant islet (left of centre), clearly taller than everything
  around it.

• Other clues: a small wooden fishing boat, people walking on the rocks, a hazy tropical sky and
  carved names (“HABIB”, “TAHER”), a sign of a spot that tourists visit.

• Region: it looks like a small tropical island on the South Asian coast, with little development.

Tools used: Google Maps (satellite view, Street View and photo-spheres), a web browser.

## Methodology
The rock shelf, the sparse vegetation and the lone tree on a flat islet narrowed the search to the
rocky coral islands of the Bay of Bengal. The tree was the key identifier, so I needed to match it
against satellite and street-level imagery.

I opened Google Maps and explored Chera Dwip, a small, rocky island at the southern tip of Saint
Martin’s Island, Bangladesh. It has a flat coral-rock shoreline and a lone tall tree on the islet
beyond.
![Chera Dwip on Google Maps, with the distant tall tree boxed in red.](figure-3.png)

*Chera Dwip on Google Maps, with the distant tall tree boxed in red.*

I compared the photo-spheres on the island with the challenge image, looking for the same tree on
the horizon and the same rock shelf. I submitted several pins around Chera Dwip, adjusting each
one based on the tree’s position relative to the shoreline, until the pin matched the true camera
location.

## Getting the Flag
Once the pin landed in the correct spot, the site showed a “Correct location!” message with the
flag.
![The success message, with the flag boxed in red.](figure-4.png)

*The success message, with the flag boxed in red.*



![Close-up of the flag.](figure-5.png)

*Close-up of the flag.*

Flag:

```RUETCTF{5aINT_mAR7in_j4w4_HoYna_0nEEeE3K_D1n} ``` 

## Takeaways
• Look for a unique landmark, such as one tall tree, rather than generic scenery.

• Terrain and vegetation narrow the region before you start browsing the map.

• Community photo-spheres on Google Maps help confirm the exact spot.

## Screenshots

![screenshot](figure-6.png)
