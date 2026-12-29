# Road2Shell

**Category:** OSINT · **Author:** LOKI

**Provided:** One image of a road and a riddle

**Goal:** Find the phone number hidden beyond the image

## Challenge Overview
We get only one image of a road and this riddle:
  A frozen scene is all you see,
  But answers lie where eyes won’t be.
  Peer past the frame to find the ring,
  And dial the prize the digits bring.

Flag format: RUETCTF{...}, with the example RUETCTF{+88012345678}, so the flag is a phone
number with its country code.
![The given image.](figure-1.png)

*The given image.*

## Analysing the Challenge
Key observations from the riddle and image:

• “Frozen scene”: a street view picture, a frozen moment of a road.

• “Where eyes won’t be” and “past the frame”: the answer is not in this cropped image, so I
  have to go to the real location and look around outside the frame.
• “Ring” and “dial”: a phone call, so the target is a phone number, which the example format
  confirms.

• Image: no sign, shop or number. It is a flat, straight two-lane road with a white dashed centre
  line, short yellow dashes outside the edge lines, thick forest on the left, wide grass on the right
  and a round forested mountain ahead.

Tools used: Google Lens, Bing, Yandex, street view.

## Methodology
Reverse image searches on Google Lens, Bing and Yandex found nothing exact, only that it looks
like the South Island of New Zealand (Haast highway). The mountains, trees and road paint looked
like New Zealand, so I started from State Highway 6 (SH6).

I first guessed the Haast Pass summit (-44.1072, 169.3548), but that was wrong. In street view the
road there is narrow and curvy inside the forest, with double yellow centre lines and a green
distance sign. I also found no phone number signs there.

So I moved along SH6 in the Haast valley in both directions, looking for the same combination:
straight road, forest left, grass right, mountain ahead and short yellow dashes. One place matched:
SH6 (Haast Pass Highway), just west of the Roaring Billy Falls car park and track junction.
  Coordinates: -43.939389, 169.284722 (looking west)
![The matching spot in street view, with the same road, forest and mountain.](figure-2.png)

*The matching spot in street view, with the same road, forest and mountain.*

The yellow dashes are the no-parking marking near the car park junction, and they fade out after a
few tens of metres going west, which explains why they are in the photo. The mountain shape,
forest, grass and road markings all match.

At the matching point I rotated the view to look past the frame:

• Behind (east): the Roaring Billy Falls car park and a brown “ROARING BILLY FALLS” sign, with
  no phone number.

• North and south: only forest, grass and marker posts.

• Down at the road: an advertisement painted onto the panorama itself by the person who
  uploaded it:
  THINKING OF A MOVE?
  CALL NICHOLAS TODAY
  +64 21 76 26 09

  ONE AGENCY
  THE PROPERTY SPECIALISTS
![The panorama, with the number on the road boxed in red.](figure-3.png)

*The panorama, with the number on the road boxed in red.*

The panorama was uploaded by a real estate agent (December 2025). The same overlay is on
three neighbouring panoramas on this straight, so I could check the digits more than once, and
they were the same each time:
  -43.939442, 169.285252
  -43.939357, 169.284458
  -43.939322, 169.284196

So the number was never on a roadside sign. It is in the street view image itself, below the cropped
part, which is the “where eyes won’t be” of the riddle.

## Getting the Flag
The number is +64 21 76 26 09 (+64 is New Zealand’s country code). Removing the spaces to
match the example format gave the flag.

Flag:

RUETCTF{+6421762609}

## Takeaways
• Look around the matched location; the answer may lie outside the original frame.

• Street view panoramas uploaded by users can carry their own text and adverts.

• Road markings help confirm or reject a candidate location.
