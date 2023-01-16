Distance Sampling for the Average Joe
================
Trent McDonald
Last updated 2023-01-16

<img src="https://github.com/tmcd82070/Rdistance/blob/master/README_files/RdistanceTopBanner.PNG" width="100%" />

## What Is Distance-Sampling?

The term *distance-sampling* refers to a set of data collection and
analysis methods designed to estimate density and abundance of some
object or target. Distance-sampling is popular in ecology and wildlife
studies where targets are typically members of a particular animal
species (e.g., deer, bears, nests, whales, etc.). Distance-sampling
represenct one of only two established methods for estimating ecological
abundance, the other being
[capture-recapture](https://tmcd82070.github.com/mra/wiki).

In ecology and wildlife, researchers typically search for targets from
mobile observation platforms (e.g., airplane, boat, truck) or on-foot
along defined sampling routes, called transects. In situations where
researchers can sight targets at any point along the route, we call
distance-sampling *line-transect sampling*. A variation on line-transect
sampling is *point-transect* sampling wherein observers stop and sight
targets at a series of locations along the route.

Both line-transect and point-transect studies collect counts of sighted
targets and either total transect length or total number of observation
points. If detection of targets out to a distance of
![w](https://latex.codecogs.com/png.image?%5Cdpi%7B110%7D&space;%5Cbg_white&space;w "w")
is perfect, counts, transect length, and
![w](https://latex.codecogs.com/png.image?%5Cdpi%7B110%7D&space;%5Cbg_white&space;w "w")
would be sufficient to compute target density in the sampled area.
Density is simply the number of targets sighted divided by the sampled
area, which under perfect detection is twice (assuming both sides of the
transect are searched) the search width
![w](https://latex.codecogs.com/png.image?%5Cdpi%7B110%7D&space;%5Cbg_white&space;w "w")
times length of the transect (Figure 1).

<img src="WIKI_files/WIKI-PerfectDetectionFig-1.png" width="100%" />

## The Problem

In the real world, the probability of detecting a target usually
declines as distance from observers increases. Targets close to the
transects are easier to see and include than targets farther from
transects. Researchers who do not recognize a decline in detection
probabilities believe that observers sight targets equally out to
distance *w* and compute the area sampled as *a* = *2wL* or *a = p*
![\pi](https://latex.codecogs.com/png.image?%5Cdpi%7B110%7D&space;%5Cbg_white&space;%5Cpi "\pi")
![w^2](https://latex.codecogs.com/png.image?%5Cdpi%7B110%7D&space;%5Cbg_white&space;w%5E2 "w^2"),
where *L* is the length of sampled transects and *p* is the number of
points sampled (these equations assume both sides of a survey route and
all directions from points were observed, hence the 2 and
![\pi](https://latex.codecogs.com/png.image?%5Cdpi%7B110%7D&space;%5Cbg_white&space;%5Cpi "\pi")).
Naive analysts then compute density estimates as the number of observed
targets divided by area sampled (i.e., *n/a*), but this naive density is
too low because *a* is too large (Figure 2). Naive, uncorrected density
estimates are too low (we say “biased low”) because researchers believe
they have sampled more territory than they actually have.

The central analysis task associated with distance-sampling is to
correct for this declination in detection probabilities. In other words,
analysts must correct for the fact that, proportionally, more far-away
targets are missed than nearby targets.

<img src="WIKI_files/WIKI-missedDetectionFig-1.png" title="Illustration of line-transects when detection declines with distance. Targets far from the transects go undetected. Naive density is too low because putative area sampled is too large." alt="Illustration of line-transects when detection declines with distance. Targets far from the transects go undetected. Naive density is too low because putative area sampled is too large." width="100%" />

## The Distance-Sampling Solution

Distance-sampling studies essentially correct for the “missing” targets
that should have been detected far from the transects.  
To do this, distance-sampling studies essentially make two assumptions
so that an *effective* sampling area can be computed. The effective area
sampled is then used to compute the corrected density estimates.

To estimate the effectively sampled area, assumptions and additional
information about target locations relative to observers are required.
Distance-sampling studies not only collected basic target counts and
transect lengths, they also collect perpendicular distances between
sighted targets and the search route (Figure 3). Collection of
perpendicular distances, from sampling route to target, is what gives
distance-sampling its name and is the method’s distinguishing feature.
These off-transect distances will be used to actually estimate the
decline in detection probabilities, but only after making two key
assumptions.

<img src="WIKI_files/WIKI-lineLayoutFigure-1.png" title="Schematic layout of a line-transect study. Observers traverse transects (black arrows) and sight targets (dots).  Off-transect perpendicular distances are calculated (red dashes)." alt="Schematic layout of a line-transect study. Observers traverse transects (black arrows) and sight targets (dots).  Off-transect perpendicular distances are calculated (red dashes)." width="100%" />

### Assumption 1: Random Target Distribution

To correct for declining detection probabilities, we must assume
something about the distribution of targets in the study area.
Otherwise, we have basis to infer missed targets at any distance. In
almost all distance-analysis studies, we assume targets are randomly
distributed relative to survey paths or point. If true, perpendicular
distances between routes and targets will be evenly distributed between
0 and
![w](https://latex.codecogs.com/png.image?%5Cdpi%7B110%7D&space;%5Cbg_white&space;w "w")
under perfect detection (Figure 4). If this assumption holds, and we see
a decline in the number of observations far away from routes, we can
infer that detection declines far from the observers, and not that fewer
targets exist far from the observers. In short, we can infer that we
missed some far-away targets if this assumption is true.

Under this assumption and if detection declines with distance, large
distances will be artificially under-represented relative to short
distances (Figure 5). This assumed fact allows us to estimate the
decline in detection probabilities because the difference between a
constant number of detections for every distance and the observed number
of detections at every distance is an estimate of detection probability
decline. In other words, if this assumption is true we can estimate
detection decline as the difference between a uniform distance histogram
and the realized distance histogram (Figure 5). This difference between
the theoretical and observed histograms is the key to (classical)
distance sampling analysis.

### Assumption 2: Perfect Detection at 0

The second assumption we need to analyze distance-sampling data is that
observers do not miss any targets at distance 0.  
Distance 0 corresponds to on the survey route or at the observation
point. We need this assumption to equate the theoretical and actual
detection probabilities at a single distance in order to scale the two
histograms to compute their difference.

Assuming all targets at the observer’s location are counted and that
objects are randomly located in space, distance-sampling analyses
estimate the decline in probability of detection as distance from the
observer increases. As detection probabilities decline, observers miss
as many objects as they observe and this “break even” distance is called
the *effective sampling distance*. Unbiased estimates of density divide
the number of organisms seen by the effective area sampled which is
calculated using the effective sampling distance.

<img src="https://github.com/tmcd82070/Rdistance/blob/master/README_files/RdistanceSeparator.PNG" width="100%" />

## Contact

Questions or interested in a future workshop? Contact the maintainer:
Trent McDonald (<trent@mcdonalddatasciences.com>)
