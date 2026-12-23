---
layout: post
title: "Which station is best connected to London?"
description: "Finding the national rail stations with direct services to the most London stations"
categories: [Railways, Data]
tags: [railway, open-data, darwin, visualisation, london]
---

I’ve always been interested in networks - where you can get to from another place. On this blog, I’ve explored many ways of visualising rail data, but I've never explored a simple question: from which national rail stations can you get to the most London stations? For example, Birmingham New Street has only one (Euston), while Clapham Junction has three (Victoria, Waterloo and London Bridge). Are there any stations that can trump that? Yes - but you may never have heard of them.

Now there are a few caveats to clarify first. This uses only national rail data - no tube, overground or tram data. We’ll also be looking over a two-week period to collect this data, so line closures could affect the figures, albeit only marginally. As with my previous posts, the data comes from my [normalised Darwin dataset](/posts/the-darwin-normalised-dataset/).

I’m also taking a fairly strict approach to what is a “London station”. In this, I’m including all the London termini (along with any below-ground stations, such as at St Pancras, Liverpool Street and Paddington), and I'm including through stations on the Thameslink core (Blackfriars, London Bridge). I’ll call these “London termini” for short, even though a couple are through stations. I’ve excluded stations often counted as London terminals, such as Waterloo East, Vauxhall, Old Street or City Thameslink, purely because these are through stations that I think are less of a “destination” from outside London.

With that out of the way - let’s get to the good bit, the visualisation!

<iframe src="https://rail.robbiea.co.uk/london-termini" width="100%" height="1000" frameborder="0" style="border: 1px solid #ddd; border-radius: 8px; margin: 20px 0;"></iframe>

Turns out there are 9 stations that get at least one service a day to 6 different London stations. These are:

- Orpington
- Petts Wood
- Sevenoaks
- Gravesend
- Dartford
- Greenhithe for Bluewater
- Northfleet
- Swanscombe
- Stone Crossing

I’ve only heard of a few of these! How did they get so many?

There are three distinct lines here, all of which are at the crossroads of lines leaving London and heading to the south east coast. Originally, two rival companies competed for passengers in Kent: the South Eastern Railway and the London, Chatham and Dover Railway. Each built its own lines into its own London termini, often running side by side to the same towns. They eventually merged in 1899 to form the South Eastern and Chatham Railway, but the duplicated lines survived - and they're clearly visible in the network diagrams for the three routes below. (If you want to know how these diagrams are made, see my [post on generating network diagrams](/posts/network-diagrams/).)

## Orpington and Petts Wood

These stations sit on the Southeastern commuter lines from Charing Cross and Victoria, while also sitting on the Thameslink core running up to Kentish Town. They also have through trains down to Sevenoaks (also on our list!) and Hastings.

<iframe src="https://rail.robbiea.co.uk/routes#PET" width="100%" height="1000" frameborder="0" style="border: 1px solid #ddd; border-radius: 8px; margin: 20px 0;"></iframe>

## Gravesend, Dartford, Greenhithe for Bluewater, Northfleet, Swanscombe, Stone Crossing

These stations all sit on the North Kent line, although only Gravesend sits on the section that also connects to HS1. Interestingly, this means you can get to St Pancras from either HS1 or the Thameslink core from Gravesend - pretty cool!

The rest of the services follow a similar pattern to Orpington and Petts Wood - running along the commuter lines to Victoria, Charing Cross, London Bridge and through the Thameslink core to Luton. Trains continue on down to Margate and Ramsgate.

<iframe src="https://rail.robbiea.co.uk/routes#GRV" width="100%" height="1000" frameborder="0" style="border: 1px solid #ddd; border-radius: 8px; margin: 20px 0;"></iframe>

## Sevenoaks

Again, Sevenoaks sits at the junction of two lines: the Hastings line to, well, Hastings, and the South Eastern Main Line down to Ashford, Dover and Ramsgate. Interestingly, not all the London termini show on the diagram below, as several of the services are very infrequent - with most serving London Bridge and Charing Cross.

<iframe src="https://rail.robbiea.co.uk/routes#SEV" width="100%" height="1000" frameborder="0" style="border: 1px solid #ddd; border-radius: 8px; margin: 20px 0;"></iframe>

## So, what have we learned?

Mostly that it’s the Victorians’ fault as to how many London termini you can access from your local station. If you live in south-east London or north Kent, you’re far more likely to get a choice of which terminus you travel to - a legacy of two companies racing each other to the coast.

The reverse is true for many of the country's largest cities. Birmingham New Street, Manchester Piccadilly and Bristol Temple Meads each have direct services to just one London station - Euston for the first two, and Paddington for Bristol. Long-distance main lines were generally built by a single company into a single terminus, so despite their size, these stations only ever get you to one corner of London.

### References
Darwin Data Feeds: https://www.nationalrail.co.uk/developers/darwin-data-feeds/
Rail Data Marketplace: https://raildata.org.uk/
