# Changelog

## v1.14.23 — 2026-12-01 (built on live v1.14.22)
- **Market opening hours work again in big cities:** our Worker cuts each request value at 300 characters, so when a city had more than about 25 markets the hours lookup lost its tail. Depending on where the cut fell, it either came back "400 osm_ids invalid" (the intermittent Nominatim 400 DD Webster saw) or quietly skipped the rest. Washington, DC got hours for 0 of its 37 markets and Lima for 0 of 49. The app now looks up hours in batches that fit: Washington, DC now has hours for 28 of 37 markets, so Events goes from 75 to 80, and Lima's Events goes from 0 to 2. The 400 console error is gone.
- **The Events tab spinner can no longer hang for 20+ s:** each hours lookup now waits at most 5 s, where before it could wait until the 25 s market deadline. The spinner now stops once the first batch is in, or after 2.5 s at most. Slow Photon or Nominatim market searches hold it for 5 s at most; before, they could hold it for 12 to 22 s. Anything that arrives later is merged and shown. With the Worker's hours lookup slowed by 18 s for Washington, DC, the Events tab finished at 21.6 s on live and at 5.1 s now. With the market searches slowed by 12 s, it went from 21.4 s to 5.8 s. With the market Photon search slowed by 11 s, it went from 11.8 s to 5.3 s. When nothing is slow, timing is the same as before: 3.5 to 3.9 s.
- Browser-only change in the markets part of the Events tab: no Worker change and no new services. Places, Date night ideas, Ticketmaster and free events, ranking and shared links are unchanged.
- Tested at iPhone size (375×812) with a cold cache in headless Chromium, live v1.14.22 against v1.14.23 served in its place, date 2026-12-01. Garden City, MI: Places 328, Date night 156, Events 24 (same as live). Washington, DC: 449/156/80 (live 449/156/75). Nairobi: 359/126/1 (same). Lima: 452–492/179/2 (live 452–492/179/0; the Places count changes between runs on both versions). Hanoi: 351/156/3 (live 351/156/2). Page width stays 375px and there are no page errors.

## v1.14.22 — 2026-11-30 (built on live v1.14.21)
- **Typing a city and tapping Find activities no longer waits on a slow Photon:** Photon (the place-name search) has been taking 5–8 s per lookup today and sometimes times out at 8 s, and only then did the app ask Nominatim. Now, when you tap Find activities or press Enter and Photon hasn't answered within 2.5 s, one Nominatim search runs alongside it and whichever gives a real answer first is used. Typing "Hanoi" and tapping Find right away used to set the location after 8.1 s and now takes 2.7 s. For Quito it went from 8.2 s to 2.6 s. When Photon answers quickly, nothing changes: in a simulated 0.3 s reply, the Photon result was used and no Nominatim request was sent.
- **One lookup per typed place instead of two:** the suggestion list and the Find tap now share the same Photon request. Typing "Hanoi", waiting 1.5 s and then tapping Find used to send 2 Photon and 2 Nominatim searches and took 8.1 s. Now it sends 1 of each and takes 1.4 s (Quito: 8.1 s to 1.4 s).
- Suggestions while typing still come only from Photon, because Nominatim doesn't allow autocomplete. As before, Nominatim is asked only if Photon fails or finds nothing. Nominatim still goes through our Worker at 1 request per second.
- Place names from Nominatim no longer show a bare postcode, so "Quito, Quito Canton, Pichincha, 170130" now reads "Quito, Quito Canton, Pichincha, Ecuador".
- Browser-only change in geocode: no Worker change and no new services. Places, ideas, events, ranking and shared links (which already carry lat/lon) are unchanged.
- Tested at iPhone size (375×812) with a cold cache in headless Chromium, live v1.14.21 against v1.14.22 served in its place. Garden City, MI: Places 332, Activities/Date night 182, Events 15. Nairobi: 355/176/1. Hanoi: 351/182/2. Quito: 395/126/5. The counts, top Places, event lists and market lists match live, page width stays 375px, and there are no page errors. Simulated Photon replies covered fast (0.4 s, Photon used), slow 4 s (Nominatim used at 2.6 s), empty or HTTP 500 (Nominatim fallback in 0.5 s), slow Photon with Nominatim down (Photon used at 4.1 s), both down (the usual "Couldn't find" message), and suggestions only with slow Photon (shown at 4.4 s, no Nominatim request).

## v1.14.21 — 2026-11-27 (built on live v1.14.20)
- **Events tab finishes loading about 5 s sooner:** market opening hours are now looked up as soon as Photon and Nominatim answer, instead of also waiting for Overpass. Overpass has been down, and its request takes 8 s to time out, so on every first visit the Events tab spinner kept going and "Markets open that day" cards stayed hidden for about 9 s. For cities with no free-events feed, those market cards are often the only events. Montevideo's two market cards (Mercado Agrícola de Montevideo and the UAM) used to appear at 9.1 s and now appear at 3.6 s. Garden City, MI's Events tab spinner used to stop at 9.2 s and now stops at 3.6 s. If Overpass does answer later, its markets are still merged in, and only the new markets without hours get one more lookup (tested with a simulated late Overpass reply). The "map servers are busy" message still appears only when Photon, Nominatim and Overpass have all failed. Browser-only change in loadMarkets: no Worker change, no new requests, the same number of Nominatim calls, and no changes to places, ideas or ranking.
- Tested at iPhone size (375×812) with a cold cache in headless Chromium, live v1.14.20 against v1.14.21 served in its place. Garden City, MI: Places 317 (done at 9.1 s in both), Activities/Date night 127, Events 15. Montevideo: Places 398, ideas 176, Events 2. Places and ideas both load in about 9 s, the same as live. Page width stays 375px, with no page errors. The Places lists, ideas count, event lists and market lists (including how many have hours) match live exactly for Garden City, Montevideo, Lisbon and Tokyo.

## v1.14.20 — 2026-11-26 (built on v1.14.19)
- **Places skips Wikipedia articles about things you can't visit:** some Wikipedia articles near a city only matched a place word in their name, so they showed as Places cards. Cape Town listed "2009 Table Mountain fire" as nature, "Disa Park" (a housing development) as a park, "Gardens Shul" (a synagogue in the Gardens neighbourhood) as a garden, and the former Green Point Athletics Stadium and Alhambra Theatre. Detroit listed the demolished Joe Louis Arena and Ford Auditorium. Garden City, MI listed the former Quo Vadis movie theater in Westland. Lisbon listed defunct theatres and the Ribeira Palace, which was destroyed in 1755. Now a Wikipedia article is skipped when its title starts with a year and ends in a disaster word (fire, wildfire, flood, storm, earthquake, explosion and similar). It is also skipped when its description says it is a housing development, residential complex, suburb, neighbourhood, township, school or college campus, a synagogue, church, mosque or chapel, or a former, defunct, demolished, disused or closed venue. Articles that also say museum, now, historic, heritage, landmark, cathedral, basilica, temple, shrine, monument, memorial, ruins, attraction, gallery, national park or nature reserve stay, for example Eastern State Penitentiary ("Former prison, now a museum"), St. Mary's Basilica, historic churches, Table Mountain National Park and the Monument to Joe Louis. OpenStreetMap places are not affected, so the open Teatro Variedades in Lisbon stays. Browser-only change (one new Wikipedia filter beside the v1.14.13 event filter); no Worker change, no new requests. No other change.
- Tested at iPhone size (375×812) with a cold cache in headless Chromium against the published free-events feed. Garden City, MI (325 places, 127 matching ideas), Cape Town (385 places, 176 ideas) and Detroit (416 places) load in about 12 s, the same as live v1.14.19 while Overpass is down. Page width stays 375px, with no page errors (the only console errors are 404s for assets not copied to the local test server). Comparing the Places lists with v1.14.19 for Cape Town, Detroit, Lisbon, Tokyo and Garden City, only the 13 places above were removed, and Tokyo had no change. 30 unit cases passed.

## v1.14.19 — 2026-11-25 (built on v1.14.18, which includes the unpublished v1.14.17)
- **Cat cafés are no longer zoos, and zoo, batting cage and holiday market ideas point at real ones:** some animal cafés are mapped in OpenStreetMap as zoos, so Seoul's 5th Places card was "🦁 랙돌고양이 카페 디캣" (a ragdoll cat café) labelled Zoo, and "🐠 Zoo or aquarium day" read "Near 랙돌고양이 카페 디캣". Places mapped as a zoo whose name says café, coffee, bar or lounge (카페, カフェ, 喫茶, 咖啡, kawiarnia, Kaffee) now count as cafés, and the zoo idea skips them. Seoul's 5th card is now 텐즈힐, which OpenStreetMap maps as a zoo, and the zoo idea reads "Near 텐즈힐 (2.5 mi)". "⚾ Batting cages" used to link the nearest sports centre of any kind. That gave Seoul a live-fire shooting range (남대문실탄사격장), Tokyo a martial-arts hall (済寧館), Kraków the Cracovia football stadium, Lisbon a swimming pool, Chicago a strength gym and Garden City, MI the Inkster Recreation Complex. Now it only links a sports, arcade, park, golf or theme-park place whose name says batting or cages (배팅, バッティング, 打撃, bateo...), and never a shooting range. None of the 6 cities has one in the map data, so there it shows as an "Anywhere idea". Butcher shops mapped as markets are no longer markets (meat/meats, butcher, boucherie, Metzgerei, carnicería, açougue, macelleria, 정육). This drops Joyview Meats from Garden City's Places, so "🎄 Holiday market with friends" now reads "Near Saturn Marketplace" instead of "Near Joyview Meats". Ideas that lose a wrong "Near ..." line also lose the small nearby boost, so they can sit a little lower in the list. Browser-only change (one classifier line, a NOT_MARKET_RE addition and 2 new IDEA_ANCHOR entries); no Worker change, no new requests. No other change.
- Tested at iPhone size (375×812) with a cold cache in headless Chromium against the published free-events feed. Garden City, MI (321 places, was 322 with Joyview Meats; 127 matching ideas; 15 events) and Seoul (503 places, 182 ideas) load in about 2.2 s, the same as v1.14.18. Tokyo, Kraków, Lisbon and Chicago load normally too. No page errors (only the local test server's favicon 404), and page width stays 375px. Across the 6 cities' full idea-anchor lists, only the Zoo, Batting cages and Holiday market lines changed. 28 in-page unit cases passed. For example, Grand Slam Batting Cages, バッティングセンター, 배팅센터, Detroit Zoo, SEA LIFE, Seoul Forest Deer Corral, Eastern Market, Butchertown Market and the Meatpacking District are kept, while the shooting range, Inkster Recreation Complex, Bat Cave Trail, Cat Café Mocha, 猫カフェ, Joyview Meats and Carnicería La Michoacana are rejected.

## v1.14.18 — 2026-11-24 (built on v1.14.17)
- **Tea room and winery ideas point at real tea rooms and wineries:** on the Activities/Date night tab, "🫖 Afternoon tea at a tea room" linked the nearest café of any kind. Garden City, MI read "Near Tim Hortons (0.4 mi)", Ann Arbor read "Near Stray Hen Cafe", Traverse City read "Near Espresso Bay" and Kraków read "Near Słodki Wentzl" (a coffee and cake café), even though Kraków has real tea rooms nearby. "🍏 Cidery or winery visit" linked the nearest bar or pub, so Garden City read "Near Joe D's", Ann Arbor read "Near Scorekeepers" (a sports bar) Kraków read "Near Cocktail Bar&Bilard" and Traverse City read "Near North Bar", even with a cider house and wineries close by. Now Afternoon tea only links a tea shop or tea room, or a café, bakery or dessert place whose name says tea (tea room, tea house, herbaciarnia/herbata, salon de thé, Teehaus, 茶館/茶室 and similar). Coffee chains and bubble tea shops never count (Starbucks, Tim Hortons, Dunkin', Costa, Caribou, Biggby, McCafé, Peet's, Second Cup, Panera, Kung Fu Tea, Gong Cha, Sharetea, Tea Ninja and similar). Cidery or winery visit only links a winery or cidery, or a bar, restaurant, café, farm or attraction whose name says so (winery, vineyard, cider, wine bar, Weingut, bodega, vinoteca, enoteca, winnica/winiarnia and similar). Ordinary pubs and bars no longer count. (Wine shops, shop=wine, are not in the map data the app loads, so they are not linked.) After the fix, Kraków's Afternoon tea reads "Near Czas na Herbatę (0.1 mi)" and its Cidery or winery visit reads "Near Dzikie Wino (0.1 mi)". Ann Arbor reads "Near TeaHaus (0.2 mi)" and "Near Bløm Mead + Cider (0.2 mi)", and Traverse City's Cidery or winery visit reads "Near Taproot Cider House (0.2 mi)". Garden City's two ideas, and Traverse City's Afternoon tea, show as "Anywhere idea" because there is no tea room or winery nearby in the map data. Ideas that lose a wrong "Near ..." line also lose the small nearby boost, so they can sit a little lower in the list. When nothing nearby fits, the idea still shows, as an "Anywhere idea" with no wrong directions. "🍷 Brewery or wine tasting flight" and all other ideas link exactly as before. Browser-only change (2 new entries in the existing IDEA_ANCHOR table); no Worker change, no new requests. No other change.
- Tested at iPhone size (375×812) with a cold cache in headless Chromium against the published free-events feed: Garden City, MI (324 places, 182 matching ideas, 20 events), Ann Arbor, MI (367 places, 182 ideas, 1 event), Kraków (445 places, 182 ideas, 8 events) and Traverse City, MI (264 places, 182 ideas) load normally in about 11–12 s, with the same counts as v1.14.17 (Overpass is still down and handled). No page errors, and page width stays 375px. Only the Afternoon tea and Cidery or winery "Near ..." lines changed on the 4 cities' full anchor lists. The in-page anchor function passed 25 new unit cases (plus the 23 earlier ones). For example, Starbucks, Tim Hortons, Biggby, Słodki Wentzl, Kung Fu Tea, Sharetea, a Tea Garden Chinese restaurant, Joe D's, Scorekeepers and a Winona's Pub are rejected, while TeaHaus, Herbaciarnia, Salon de Thé, Teehaus, Pracownia Herbaty, 茶室, Winnica, Weingut, Enoteca, a wine bar and a cider mill are accepted.

## v1.14.17 — 2026-11-23 (built on live v1.14.16)
- **Farm and science ideas stop pointing at farmers markets and monuments:** on the Activities/Date night tab, "🐐 Petting farm visit" linked any place tagged as a farm shop, so Garden City, MI read "Near DDee's Farmers Market (3.1 mi)" with directions to a farmers market. Toruń linked "Owocowe Love" (a fruit shop) and Olsztyn linked "Sezonowa sprzedaż owoców i warzyw" (a seasonal fruit and vegetable stand). The farm outings "🍓 Pick-your-own at a farm or orchard", "🌽 Get lost in a corn maze", "🍩 Cider mill donuts + cider", "🚜 Hayride at a farm" and "🍎 Apple picking" also pointed at DDee's Farmers Market in Garden City. "Science center visit" in Kraków read "Near Nicolaus Copernicus Monument, Kraków (0.2 mi)" (a statue), because the pattern for Copernicus science centres also matched monuments. Now Petting farm visit only links a farm, zoo or attraction whose name says so (petting, farm/farms, city/children's farm, Kinderbauernhof, kinderboerderij, mini zoo, zagroda). Markets, farm stands and farm shops never count. The five farm outings still link the nearest farm or orchard, but skip anything named as a market (market, Markt, marché, mercado, mercato, targ, rynek, bazaar). Science center visit skips monuments, statues, busts, memorials and graves (monument, statue, pomnik, popiersie, Denkmal, grób/grave, tomb) and art museums (sztuki). After the fix, Garden City's Petting farm and the five farm outings show as "Anywhere idea" (no farm nearby in the map data), and "🥕 Farmers market + cook what you buy" still reads "Near DDee's Farmers Market (3.1 mi)". Toruń's Petting farm visit reads "Near Mini Zoo Brzoza Toruńska (5.1 mi)", and Kraków's Science center visit reads "Near Muzeum Politechniki Krakowskiej (0.9 mi)" (the Kraków University of Technology museum). Chicago ("Farm-in-the-Zoo") and Ann Arbor ("The Petting Farm at Domino's Farms") are unchanged. All other ideas link exactly as before. Browser-only change (the existing IDEA_ANCHOR table, 5 new entries + 2 edited); no Worker change, no new requests. No other change.
- Tested at iPhone size (375×812) with a cold cache in headless Chromium against the published free-events feed: Garden City, MI (324 places, 182 matching ideas, 13 events), Toruń (319 places, 127 ideas, 1 event), Kraków (445 places, 127 ideas, 7 events) and Ann Arbor (367 places, 182 ideas) load normally in about 11–12 s, with the same counts as v1.14.16 (Overpass is still down and handled). No page errors, and page width stays 375px. The in-page anchor function passed 23/23 unit cases. For example, DDee's Farmers Market, a farm stand, "Farmington Hills" and the Copernicus Monument/Statue/Denkmal are rejected, while Farm-in-the-Zoo, Kinderbauernhof, Mini Zoo, Copernicus Science Centre, Centrum Nauki Kopernik and Plymouth Orchards are accepted.

## v1.14.16 — 2026-11-20 (built on live v1.14.15)
- **Bookstore ideas point at real bookshops:** on the Activities/Date night tab, "📚 Bookstore crawl + pick a book for each other" and "📖 Cozy bookstore + café afternoon" pointed at the nearest café of any kind, because bookshops weren't on their list of places to link. Buenos Aires, a city full of bookshops, showed "Near Starbucks (0.0 mi)" with directions to Starbucks. Seoul showed 스타벅스 (Starbucks), Cape Town showed "Woolworths Now Now Cafe CTC" and Garden City, MI showed "Tim Hortons". "🎲 Board game café" also pointed at any café: Starbucks in Buenos Aires and Seoul, Woolworths in Cape Town. Now the two bookstore ideas only link a bookshop, or a café, tea room or market whose name says books (book, librería, librairie, Buchhandlung/Bücher, księgarnia, 書店/本屋, 서점/책방/문고 and similar). "Board game café" only links a game café or game shop, or a café or bar whose name says board games (board game, game café/bar, Spiele, jeux, juegos, 보드게임, ボードゲーム, 桌游). When nothing nearby fits, the idea still shows, as an "Anywhere idea" with no wrong directions. Results after the fix: Buenos Aires reads "Near Obel Libros (0.1 mi)" for both bookstore ideas and "Near 5 A La Cara (0.4 mi)" for Board game café. Seoul reads "Near 어린이 동아 (0.2 mi)" (a bookshop), and Cape Town reads "Near Book Lounge (0.3 mi)". Garden City's Board game café still reads "Near Pandemonium Games & Hobbies (0.2 mi)". All other ideas link exactly as before. Browser-only change (3 new entries in the existing IDEA_ANCHOR table); no Worker change, no new requests. No other change.
- Tested at iPhone size (375×812) with a cold cache in headless Chromium against the published free-events feed: Garden City, MI (316 places, 182 matching ideas, 20 events, the same as live today), Buenos Aires (388 places, 126 ideas, 8 events), Seoul (498 places, 182 ideas) and Cape Town (394 places, 176 ideas, 3 events) load normally in about 11–12 s (Overpass is still down and handled). No page errors, and page width stays 375px. The name patterns passed 19/19 unit cases. For example, Starbucks, Tim Hortons, Woolworths café, Biblioteca Nacional and GameStop are rejected, while "The Book Lounge Café", "Librería Café", "한양문고&카페", "Spielecafé" and "보드게임카페" are accepted.

## v1.14.15 — 2026-11-19 (built on live v1.14.14)
- **Ideas only say "Near ..." when the place really fits:** on the Activities/Date night tab, ideas named after a specific kind of place were pointed at the nearest place of a loosely related type. In Kraków, "🌺 Botanical garden or conservatory visit" said "Near Skwer im. prof. Jacka Woźniakowskiego (0.1 mi)" (a small square) with directions there, even though the Jagiellonian University Botanical Garden is 0.6 mi away. "Science center visit" pointed at "Mury Obronne" (the old city walls). In Melbourne, "Planetarium show" and "Science center visit" pointed at the ANZ Banking Museum. In Garden City, MI, "Planetarium show" pointed at Wayne Historical Museum, and in Porto, "Petting farm visit" pointed at Sea Life (an aquarium). Now Planetarium show, Science center visit, Botanical garden or conservatory visit, Botanical garden stroll, Petting farm visit and Observatory open night only link a place of that kind. That means the right category, or a related one (museum, park, garden, zoo, attraction) whose name says so: planetarium/planetário, science/ciência/technik, botanical/conservatory/arboretum, petting/city farm, observatory/Sternwarte. Music conservatories, Christian Science reading rooms and aquariums are excluded. When nothing nearby fits, the idea still shows, as an "Anywhere idea" with no wrong directions. After the fix, Kraków's botanical idea reads "Near Ogród Botaniczny Uniwersytetu Jagiellońskiego (0.6 mi)", Porto's Planetarium show reads "Near Planetário do Porto (0.7 mi)", Melbourne's Science center visit reads "Near Scienceworks (4.0 mi)" and Chicago's Petting farm visit reads "Near Farm-in-the-Zoo (2.7 mi)". All other ideas link exactly as before. Browser-only change; no Worker change, no new requests. No other change.
- Tested at iPhone size (375×812) with a cold cache in headless Chromium against the published free-events feed: Garden City, MI (324 places, 182 matching ideas, 31 events, the same as live), Kraków (440 places), Porto, Melbourne and Chicago load normally in about 11–12 s (Overpass is still down and handled). No page errors, and page width stays 375px. The in-page anchor function passed 9/9 unit cases (e.g. a music conservatory and Sea Life are rejected, Farm-in-the-Zoo and Sternwarte are accepted).

## v1.14.14 — 2026-11-18 (built on v1.14.13, PR #44, which is built on live v1.14.12)
- **No more "Undefined" event categories:** Ticketmaster fills in empty categories with the word "Undefined", and the Events tab printed it as-is, e.g. "🎟 Line Dance Lessons at Diamondback Music Hall | Undefined · 7:00 PM" (seen live for Garden City, MI on Wed, Nov 18). Ticketmaster's catch-all labels "Miscellaneous" and "Other" showed up the same way, e.g. "USA Hockey National Team Development Program vs. Youngstown Phantoms | Miscellaneous" (Sat, Nov 21). Now the card shows the most specific real category: genre, then sub-genre, then segment (so the hockey game reads "Sports"), or just "Event" when Ticketmaster gives none. The placeholder words also no longer feed the vibe matching. Display-only change in the browser; no Worker change. No other change.
- Tested at iPhone size (375×812) with a cold cache in Chromium against the published free-events feed: Garden City, MI on Nov 18 (24 event cards, the same as live; Line Dance now reads "Event") and Nov 21 (39 cards, the same as live, no "Undefined" or "Miscellaneous" labels), and Places for Valparaíso, Chile load normally. No page errors, and page width stays 375px.

## v1.14.13 — 2026-11-17 (built on live v1.14.12)
- **No more historical events posing as landmarks:** Places pulls nearby attractions from Wikipedia, and articles about events that merely mention a place word slipped in. Kyoto showed "📸 Siege of Sanjō Palace" (a 1160 siege) as its 4th place, with a Viator link; Paris and Washington, D.C. had cinema attacks and a 2023 vehicle-ramming crash. Wikipedia articles whose title or description says they are a siege, battle, attack, bombing, massacre, riot, fire, crash, earthquake or similar are now skipped (also Japanese titles ending in の戦い/の乱/の変/事件). Anything described as a monument, memorial, battle site, hill, battlefield, fort, park, museum or similar stays, so e.g. "Battle of Britain Monument", "Virginia Monument", "Little Round Top" and "East Cemetery Hill" are kept. Browser-only filter; no Worker change. No other change.
- Checked against Wikipedia near Kyoto (en + ja), Paris, Garden City MI, Gettysburg, Washington D.C., Istanbul, Sydney, Chicago and London: 4 event articles dropped from Places, no real places dropped.

## v1.14.12 — 2026-11-16 (built on live v1.14.11)
- **No more ticket add-ons posing as events:** Ticketmaster also lists extras for a show as separate "events", so the Events tab could show "Los Tigres del Norte - Suite Rental" right under the real concert (seen live for Garden City, MI on Sat, Nov 21), plus things like "Lee Brice: Sunriser Tour | Caesars Ticket + Hotel Packages", "Upgrade: Mezzanine Bleachers", "VIP Pre-show Tour Add-on" and "Gift Card Redemption". Those listings are now skipped: anything Ticketmaster marks as an Upsell, and names ending in Suite Rental, Ticket + Hotel Packages, Add-on or Parking, or starting with Upgrade:/Upsell:/Parking:. The real show is always listed on its own, so nothing real is lost. Display-only filter in the browser; no Worker change. No other change.
- Checked against 1,000 upcoming Ticketmaster listings (Detroit, New York, Chicago, Los Angeles, London): 23 add-on listings dropped (16 distinct names), no real shows dropped (e.g. "Los Tigres del Mundo", "Little Big Town - For The Art Of It Tour", "FRAMELESS" stay). Name checks also keep look-alikes such as "Parking Lot Pimps", "Hotel California - Eagles Tribute" and "The Suite Life Tribute".
- Tested at iPhone size (375×812) with a cold cache in WebKit: Garden City, MI (Sat, Nov 21, social: the Suite Rental card is gone, the real Los Tigres show stays) and Kraków, Poland load normally. No page errors, and page width stays 375px.

## v1.14.11 — 2026-11-14 (built on live v1.14.10)
- **Event times in standard 12-hour form:** a user noticed events were showing military time (e.g. 19:00). Ticketmaster cards, free-event cards, market hours on the Events tab, and place opening hours now display as 12-hour times with AM/PM (e.g. 7:00 PM, 12:00 PM, 12:15 AM). Ranges that share AM/PM collapse the suffix (18:00–20:00 → 6:00–8:00 PM); ranges that cross noon or midnight keep both (11:00–13:00 → 11:00 AM – 1:00 PM). The formatter reads the clock time as written and does not use `Date`/`toLocaleTimeString`, so an event's local time is not shifted by the browser's time zone. The 📅 Add to calendar `.ics` file is unchanged (still iCalendar 24-hour / UTC). Sorting and stored data are unchanged.
- Tested at iPhone size (375×812) with a cold cache in WebKit and Chromium: Garden City, MI (34 event cards) and Detroit (38 event cards). No 24-hour times like 19:00 on any card; times show as 7:30 PM, 1:30–4:00 PM, 11:00 AM – 12:00 PM. The in-page formatter was unit-tested for 00:00, 00:15, 09:05, 12:00, 12:30, 13:00 and 23:59. Add to calendar still downloads a valid `.ics` (Afternoon Movie, 1:30–4:00 PM ET → `DTSTART:20261114T183000Z` / `DTEND:20261114T210000Z`). The same event times appeared in America/Los_Angeles as in America/Detroit (no time-zone shift). No page errors, and page width stays 375px.

## v1.14.10 — 2026-11-13 (built on live v1.14.9)
- **Friendly market status instead of raw server errors:** when no markets were found and one of the map sources failed, the Events tab printed the raw error, e.g. "Markets: Overpass: dilly-dally-events.dilly-dally.workers.dev: timed out after 8s" (seen live for Marfa, TX while Overpass is down). Now it says "Some map data is slow to load right now, so a few small markets may be missing." when Photon or Nominatim still answered, or "Couldn't check markets right now because the map servers are busy. Try again in a few minutes." when Photon, Nominatim and Overpass all failed. The raw text is kept in `state.mk.errRaw` for debugging. No other change.
- Tested at iPhone size (375×812) with a cold cache in WebKit and Chromium: Marfa, TX (Overpass timing out: the softer line), Marfa with Photon and Nominatim blocked (the "map servers are busy" line), Osaka (a market found, no message), Garden City, MI and Nairobi load normally. No page errors, and page width stays 375px.

## v1.14.9 — 2026-11-12 (built on live v1.14.8)
- **Practical library services stay out of the fun list:** "Homebound Delivery Service" (Westland) and support-group listings came tagged with a vibe (e.g. nerdy) in the free-events feed, so they could rank as vibe matches and got the new 📅 Add to calendar link. The `FREE_UTIL` filter now also catches homebound, delivery service and support group. Those cards are treated like the other library utilities: no vibe match, ranked last, and no Add to calendar link. No other change.
- **Computer classes and one-on-one tech help count as nerdy again** (Alex's Oct 30 ask): removed computer basics, tech help, online shopping helps, Microsoft/Excel/word processing and one-on-one computer assistance from the utility filter, so they keep their nerdy vibe and get the Add to calendar link.
- Tested at iPhone size (375×812) with a cold cache in WebKit and Chromium: Westland, MI, nerdy, Nov 25 — before, Homebound Delivery Service was the #1 event card with a calendar link; now it is 15th of 16 with no calendar link. Garden City, MI (35 event cards) and Kyoto load normally, no page errors, page width stays 375px.

## v1.14.8 — 2026-11-11 (built on live v1.14.7)
- **📅 Add to calendar on events:** every Ticketmaster and free-event card on the Events tab now has an "Add to calendar" link next to Details/Tickets and Maps. Tapping it downloads a standard `.ics` file (iPhone/iPad open it straight into Calendar; Google Calendar, Outlook and Android import it). The file is built in the browser: nothing is sent anywhere, no new third-party service, script or tracker, and no affiliate link.
  - Title, venue/address as location, the event's link as URL, and a short "times can change, check before you go" note.
  - Times: Ticketmaster `dateTime` (UTC) and free events whose start has a UTC offset are written in UTC, so they land at the right time in any time zone. Otherwise the local time is used. With no end time, it's 2 hours. Events with no time (or TBA) are all-day. A multi-day free event becomes an all-day entry on the date you searched.
  - Not shown on market cards (they're open hours, not events) or on practical library services that are filtered as utilities.
- Tested at iPhone size (375×812) with a cold cache in WebKit and Chromium for Garden City, MI (5 of 5 event cards with the link, valid `.ics`; e.g. Veterans Day Ceremony 11:00–13:00 ET → 16:00–18:00Z) and Cape Town (the Ticketmaster card has the link, the 4 market cards don't). No page errors, and page width stays 375px.

## v1.14.7 — 2026-11-10 (built on live v1.14.6)
- **Date night landing pages:** new `/ann-arbor-date-night`, and `/detroit-date-night` and `/royal-oak-date-night` rewritten from a short blurb into real guides (12–14 verified local date ideas each, grouped by winter/holiday, shows, free/outdoors and daytime, with a short FAQ and a source link per idea). Every CTA opens the app with the city filled in, the romantic mood and the Date night tab (`./?q=…&lat=…&lon=…&mood=romantic&tab=date&ref=seo-date-<city>`), using the existing v1.11 share-link parser (one auto-run on load, like the other landing links; unknown `ref` is ignored). No scripts on the landing pages and no Viator links.
- **Footer Explore links:** added "Date night ideas in Ann Arbor" and renamed the Royal Oak link to "Date night ideas in Royal Oak, MI". No other change to index.html.
- **sitemap.xml:** added `/ann-arbor-date-night`; lastmod 2026-11-10 for `/`, `/detroit-date-night`, `/royal-oak-date-night`, `/ann-arbor-date-night`.

## v1.14.6 — 2026-11-10 (built on live v1.14.5)
- **Wider Viator search lines:** on top of the existing name-only links, every searched city now gets a "Tours & experiences in {city}" line near the top of Places, and the Activities/Date night tab gets three search lines (Sunset cruises, Wine tastings, Food tours). Events, free stuff, parks, libraries and restaurants stay link-free. Same affiliate params (pid=P00328934, mcid=42383, medium=link, campaign, rel="sponsored noopener").
- **WebKit 375px overflow:** the Setting dropdown (“Let the weather decide”) no longer widens the page by ~4px on WebKit at a 375px viewport.

## v1.14.5 — 2026-11-10 (built on live v1.14.4)
- **Honest "rest of today" weather:** late in the evening at the chosen place (common when you look up a city in another time zone), today's forecast only has a few hours left. The high and low then came from those last hours, so it could read "48° / 48°F" as if that were the whole day. Now, when fewer than 6 forecast hours of the place's day remain (MET Norway), or NWS only has a "Tonight" period left, the weather line says "rest of today" after the temperatures. If the high and low are equal, it shows a single temperature (e.g. "48°F") in the weather line and the date chips. Full days are unchanged.

## v1.14.4 — 2026-11-09 (built on live v1.14.3)
- **Stock exchanges no longer show up as markets:** some OSM and Wikipedia entries for stock and securities exchanges are tagged or described as a "market". Places then showed them as 🧺 markets, and the Events tab listed them under "Markets open that day". Examples: B3 in São Paulo (Wikipedia: "Brazilian stock exchange and OTC market") and the Nairobi Securities Exchange (OSM `amenity=marketplace`). A shared `NOT_MARKET_RE` filter now covers stock/securities/financial exchanges, bourse/Börse/Borsa/bolsa de valores, 証券/取引所/交易所, supermarkets/hypermarkets and marketing/market research. It is checked in three places: the Wikipedia classifier (such pages are skipped), `classify()` for `amenity=marketplace` (name + description), and `mkAdd()` for the market-hours list (Photon, Nominatim and Overpass). Real markets (Eastern Market, Mercado Municipal, Marché, Markt, 市場) are not affected.

## v1.14.3 — 2026-11-06
- **Places stay useful while Overpass is down:** Photon tag batches now also ask for Overpass-heavy vibe types Photon can filter — adventure/high-ropes parks, dance studios, climbing/karting/axe throwing, zip lines, pastry/confectionery/chocolate shops, pottery, wineries and cider — so cozy/adventurous/nerdy place vibes still fill from Photon when the Overpass mirrors time out.
- **Honest Places status:** when Overpass fails or is skipped after repeated failures, and places still loaded, the status says Overpass is unavailable and that Photon, Wikipedia and Nominatim are filling in (instead of looking like a total failure or staying silent).
- **`dd_ov_fail` resets on success:** a successful Overpass response (places or farmers markets) clears `sessionStorage dd_ov_fail` so a prior outage does not keep skipping Overpass for the rest of the session once mirrors recover.
- **Worker Overpass hardening:** empty or missing `elements` from a mirror is a soft failure (try the next mirror; do not cache the empty body), so a bogus 200-empty mirror cannot poison the 1 h edge cache. Added `overpass.private.coffee` as a third mirror and raised the per-mirror abort from 12 s to 18 s. `overpass.osm.ch` is not used (returns empty with a bogus timestamp). v1.14.1 client behavior kept: no direct-browser retry after a Worker 502/429.

## v1.14.2 — 2026-10-30
- Added Impact site-verification meta tag in <head> (Fever affiliate program). Meta tag only, no script.

## v1.14.1 — 2026-10-30 (built on v1.14)
- **No direct browser fallbacks when our relay answers with an upstream error:** Overpass and Nominatim calls go straight to `overpass-api.de` / `overpass.kumi.systems` / `nominatim.openstreetmap.org` only if the Worker route is missing (HTTP 403/404/405) or the Worker itself can't be reached. A Worker 502/429/timeout means the public server is down or limiting too, so the call now just fails quietly. Before, it was retried from the browser, which failed CORS in Safari, logged console errors and added up to ~8 s per call. Places still fill from Photon, Wikipedia and Nominatim while Overpass is down.
- **MET Norway only through the Worker:** the direct `api.met.no` fallback was removed (MET requires an identifying User-Agent, which browsers can't send, and it failed CORS in Safari). NWS is unchanged for US forecasts.
- **"City, ST" share links:** a two-letter US state abbreviation at the end of a place name (e.g. `?q=Garden City, MI`) with US coordinates is now read as the state, not as a country code. Holidays use `US` (not `MI`), and the US-only Eventbrite/Meetup/Bandsintown links work again.
- **Holiday lookup is silent when it fails:** a date.nager.at outage no longer shows a red error and Retry button on the Events tab. Holidays simply don't appear; `state.ev.holErr` is kept for debugging.

## v1.14 — 2026-10-29
- **Places and Activities dividers:** with moods picked, matching items come first, then a thin divider: "Other things nearby" / "Other ideas", or "No places (ideas) found that match that vibe (those vibes), here are some others:" when nothing matches. Counts and "Show more" still work; there is no divider without moods.
- **Deeper place vibes:** historic buildings, plaques and memorials are now nerdy (primary) and chill, never adventurous. New OSM types, still in the single Overpass query through the Worker /osm route:
  - climbing, trampoline, kayak/boat rental, go-karts, axe throwing, zip line/ropes
  - tea rooms, bookshops, board-game shops/cafés, dessert
  - science centers, observatories, makerspaces
  - bakeries, food halls, wineries/cider (ranked below attractions)
  - dance studios, paint-and-sip/pottery studios
  
  With moods picked, the result pool can hold up to 8 matching items per type (up from 4).
- **Idea abundance:** 110 new ideas (coloring books, karaoke out and at home, thrift shopping and more), all with honest mood profiles. All 197 ideas are in the pool with or without a mood (the no-mood list now differs from v1.13 but keeps the at-home slotting, weather/season rules and the varied top 5). Every vibe now has 33+ ideas. The Viator rules are unchanged; name-only links were added for the cooking class and the food tour.
- **"Social" means other people around:** social was removed from 35 ideas a couple or family does on its own (batting cages, golf range, language app race, home dance party, escape room, bowling, arcade, card/board/video game nights, rooftop drinks, etc.). It stays on pickup games, pickleball, fun runs, karaoke, trivia, game cafés, group classes, festivals, open mics, volunteering, hosting, and dance classes.
- **Weather on "Let the weather decide":** nice weather now gives outdoor ideas only a mild boost (+1.5); indoor ideas no longer drop below the vibe divider. Bad weather still demotes outdoor ideas; explicit Indoor/Outdoor settings and Places ranking are unchanged.
- **22 more group ideas** (run club, group hike, library class, dance social, pub quiz, board game meetup, pottery class, garden volunteer day, Friendsgiving, holiday market, watch party, bonfire, tailgate, group bike ride, cookie swap, craft night, museum members' night, choir/drum circle, bowling league, ugly-sweater party, white-elephant swap); 219 ideas total.
- **Places dedupe:** near-duplicate names within ~150 m collapse into one card (normalized names of 6+ characters, edit distance ≤ 2, e.g. "Urban Kyaks" vs "Urban Kayaks"); the record with more tags is kept.
- **Free-events loader:** uses `bbox_unpadded` expanded by the radius (with the cos(lat) correction) when present and valid, otherwise the padded bbox. Works with the slimmer region files (no id/address/region/country/cost/source fields).
- **Find activities starts the search (results no longer auto-update):** editing any field (Where, including picking a suggestion, "Use my location" or the ✕ clear button; date strip or date picker; moods; people; budget; radius; setting) no longer rebuilds results. Results are built from a snapshot of the form taken when "Find activities" is tapped (or Enter in Where); late weather/places/events fetches fill in that search only. First load without URL params shows no results ("Fill in what you can, then tap Find activities"; a saved place is pre-filled). Share links with params still auto-run once.
  - After a search, changed settings highlight the button and show "Settings changed. Tap Find activities to update the results."; the cue clears when settings match the results again or after Find.
  - Find shows "⏳ Finding…" (disabled) until results render, then scrolls to the results if they're below the fold. Find with unchanged settings re-shuffles ideas and re-runs. Empty Where shows an inline message; the ✕ button clears only the field and keeps the current results.

## v1.13 — 2026-10-29
- **Moods really change results (all three tabs):** every place type, idea, Ticketmaster genre and free-event category now has a short mood profile: one primary mood plus up to 2 secondary ones (`CAT_PROF`, `IDEA_PROF`, `TM_MOOD`, `FREE_CAT`; the `CATS`/`ANYWHERE` arrays are unchanged). Scoring: primary +5, secondary +2, and a bonus when an item matches several of the selected moods. Items that match no selected mood get −6 and always come after every matching item, including in the top-5 diversity pass, the at-home idea slotting and the events source balancing. The "why" line names the vibe in plain words (e.g. "cozy: warm and low-key"). Markets count as foodie (primary). Rankings with no mood selected are unchanged.
- **Events divider:** with moods selected, matching events come first, then a thin divider ("Other things happening that day", or "No <moods> events found that day; here are some others:" when nothing matches), then the rest in normal order. "Show more" is unchanged; no divider without moods.
- **Free-event `vibes`:** when an event has a `vibes` array, its valid mood ids (at most 3, unknown ones ignored) are used as its moods: the first is primary, the rest secondary. `[]` marks a practical service (util). The adults/21+/seniors and kids→never-romantic filters and `FREE_UTIL` still apply. Events without `vibes` keep the inferred moods, capped at 3.
- **Regional free-events feed:** `loadFree()` now reads `./data/free-events/index.json` and fetches, in parallel, only the region files whose padded bbox intersects the search circle (radius converted to degrees, with a cos(lat) correction) and whose `date_range` covers the date. Each region is cached by path, and a region that fails is skipped. The index is validated: `files` must be an array, and each path must match `^free-events/[a-z0-9-]+\.json$`. If the index is missing or invalid, it falls back to the legacy `./data/free-events.json`. No region fetches when nothing matches (e.g. Paris).
- **Mobile:** `.row>div{min-width:0;max-width:100%}` and `select{max-width:100%}`, so the "Let the weather decide" select can't widen the page at 375/320px.

## v1.12 — 2026-10-29
- **Tab/heading rename:** second tab is now "🚲☕💕 Activities/Date night" (wraps cleanly on mobile via `<wbr>`/`&nbsp;`; `.tab` wraps at ≤520px). Panel heading renamed "💡 Date night ideas" → "💡 Things to do together". `?tab=date` still opens this tab.
- **Ideas 57 → 87:** 30 new things to do together — planetarium show, botanical garden/conservatory, lookouts, sunsets, drive-in, roller skating, trampoline park, pick-your-own, thrift/antique hunt, bookstore crawl, live music, gallery hop, kite flying, sledding; seasonal (snow fort, leaf pile, holiday lights, backyard campout, s'mores); at home (card games, bake cookies, indoor picnic, movie marathon, dance party, LEGO build-off, paint-and-sip, homemade pizza, scavenger hunt, charades/Pictionary, two-person book club).
- Ideas now carry season/weather/at-home tags (`IDEA_OPT`, `ideaFit`): snow ideas only with snow/freezing winter weather, clear-sky ideas hidden in rain, at-home picks boosted in rough weather, southern-hemisphere seasons flipped. First view interleaves at-home and out-and-about ideas (every 3rd slot; every 2nd when it's rainy). Cards show "At home".
- **Places:** planetariums are now found and ranked (tier 1, museum-like). Viator links for "Planetarium show" and planetarium places map to museum searches; still name-only, never on gardens, lookouts, at-home ideas, movies, food, events, markets, libraries or free stuff.
- **Desktop background:** soft landscape illustration (`bg-landscape.webp`, `.jpg` fallback, 1280×720) as a fixed `body::before` layer, only at ≥900px (mobile never downloads it). Opacity **0.40** in light mode, 0.12 + dimmed in dark mode; cards remain solid; no layout shift.

## v1.11 — 2026-10-29

### Added
- **SEO and sharing (requested by DD Mark):**
  - Title "Dilly-Dally — What should we do?" and a meta description.
  - Canonical URL https://letsdillydally.com/.
  - Open Graph and Twitter card tags, with a new `og-image.png` (1200×630, about 50 KB).
  - WebApplication JSON-LD: free, no ratings.
  - `robots.txt` and `sitemap.xml` covering /, /privacy and the 5 landing pages.
  - IndexNow key file `7ff6c1c1b865ab3d35b3acb87ff1aa3a.txt`.
- **Shareable links:**
  - Format: `?q=&lat=&lon=&date=&mood=a,b&budget=0-3&setting=auto|indoor|outdoor|any&tab=places|date|events`.
  - Params are validated, and invalid values are ignored. Characters that could inject HTML are stripped from `q`. Valid params override saved settings.
  - With no params, behavior is unchanged (no default city).
  - New 🔗 Share button, shown once a location is set. It uses `navigator.share`, falls back to copying the link to the clipboard (with a "Link copied" message), and as a last resort shows a selectable link field.
  - Coordinates are rounded to 3 decimals, even for "Use my location".
  - When the page was opened from a shared link (or after Share is used), the address bar stays in sync via `history.replaceState`, so no history entries are added.
- **Static landing pages** (crawlable without JS; each has a preset button into the app):
  - /detroit-rainy-day
  - /detroit-date-night
  - /detroit-free-this-weekend (the button computes the coming Saturday when the page loads and on click)
  - /royal-oak-date-night
  - /ann-arbor-with-kids
  - A subtle "Explore" line in the footer links to them.

### Changed
- Museum Viator links now require a museum/gallery-type word in the name, or a tourism=museum tag plus a Wikipedia/Wikidata reference or a website. This drops tag-only entries such as "Heritage Hall" and "Legacy Beacon" in Detroit.

## v1.10 — 2026-10-29

### Changed
- Viator links still appear only on suggestion names (plus the small "via Viator ↗" label). There are no separate Viator lines; matching is now wider.
  - Museums: OSM `tourism=museum`, plus galleries or attractions whose name is museum-like. They link to "museum tour {city}" (`dd-museum`). Entries whose name ends in "Building" or "House" are skipped.
  - New name patterns: bike tours/rentals (`dd-biketour`), ghost/haunted tours (`dd-ghosttour`), history/heritage tours (`dd-historytour`), kayak/canoe/paddleboard (`dd-kayak`), day trips (`dd-daytrip`).
  - Landmark rule widened: monastery, abbey, aqueduct, ruins and historic site now count; apartments, stores, shops and farms are excluded.
  - Date night ideas now linked: Museum wander → museum tour, Bike ride → bike tour, Scenic drive → day trip.
  - New ideas: "Ghost or history walking tour", "Kayak or paddleboard outing", "Sunset or river cruise". Each one's name is its link.
  - The `VIATOR` config now maps each type to [search words, campaign] in one table.
  - Tooltip now reads "Search tours & experiences for … in {city} on Viator", so it doesn't imply a ticket is needed (e.g. free museums).
  - Still never linked: events, the free feed, holidays, markets, parks, nature areas, trails, gardens, libraries, restaurants, cafés, bars, playgrounds, beaches.

## v1.9 — 2026-10-29

### Added
- Viator affiliate links. On bookable experiences, the suggestion's name itself links to a Viator search for similar activities in the chosen city. There's no separate button and no pop-up.
  - It opens in a new tab with `rel="sponsored noopener"`, next to a small muted "via Viator ↗" label. The tooltip says "Search similar … options in <city> on Viator", so it doesn't promise an exact match.
  - Date night ideas that get links: paint night (painting class), escape room (escape game), pottery/craft workshop (pottery class), try a new cuisine and dessert crawl (food tour), brewery/wine tasting (wine tasting), and neighborhood photo walk (walking tour).
  - Places that get links: escape rooms, landmark-type sightseeing attractions (palace, castle, monument, fountain, tower, cathedral, temple, …, but not buildings, houses, centers or parks) as "things to do", and any place named like a boat tour or cruise, food tour, cooking class or walking tour.
  - Never linked: parks, nature, gardens, trails, libraries, restaurants, cafés, bars, markets, farms, playgrounds, dog parks, beaches, events (free, Ticketmaster, the DD Eyes And Ears feed), and holidays.
  - Existing Maps, Website/Wikipedia, OSM, Find deals and Groupon links stay as secondary links.
  - All settings live in one `VIATOR` constant: base URL, pid, mcid, medium, category maps, and the optional Detroit destination page. Campaign codes are `dd-<category>`. There's no API, no key and no tracker.
- Footer note now reads: "Some links are affiliate links (e.g. Viator); Dilly-Dally may earn a commission at no extra cost to you."

## v1.8.1 — 2026-10-29

### Fixed
- Far-date weather (more than 10 days out) sometimes showed no weather line or stayed stuck on "Loading weather…" when the date was changed while the NWS/MET forecast was still loading, when the date was picked before a location, after rapid date changes, or after clearing the location mid-load.
  - Weather now has a single `ensureWx()` path. It runs on every date change, as soon as a location is set (the history lookup no longer waits for NWS/MET to finish), and when the forecast load completes.
  - Forecast loads carry a generation token (`wxGen`), so a stale load from an older location never overwrites a newer one. Clearing the location invalidates any load in flight.
  - Stale history responses are stored under their own location|date key and only redraw if they still match the current selection.
  - "Loading…" only appears while a request is actually in flight. Otherwise the line always ends in a forecast, "Typical for this date", or "Weather unknown" with Retry. History lookups also have a hard 20s watchdog.

### Changed
- Privacy page link enabled in the footer (`SHOW_PRIVACY_LINK=true`), now that privacy.html is approved (effective October 29, 2026).

## v1.8 — 2026-10-29 (weather/geocoding sources, footer, privacy draft)
- **Open-Meteo removed everywhere.** Its free tier is non-commercial.
- **Forecast, US:** the National Weather Service (api.weather.gov `/points` → `forecast` + `forecastHourly`), called straight from the browser (CORS `*`, no key). It covers about 7 days.
- **Forecast, worldwide and beyond NWS:** MET Norway Locationforecast 2.0 compact, through the Worker's `/weather/met`. The Worker sets an identifying User-Agent, rounds coordinates to 4 decimals and caches 30–60 min (respecting Expires). It covers about 9–10 days. For US locations, MET fills the days NWS doesn't cover. If NWS fails, MET covers everything.
- **Dates past the forecast:** the Visual Crossing Timeline through the Worker's `/weather/history` (secret `VC_KEY`). Each call is 1 record (`include=days` with minimal elements). Climate-stats answers are cached 14 days and real long-range forecasts 6 h. Without a key the route returns a JSON 503 "not configured", and the app shows "Forecast not available this far out yet" without filtering outdoor options.
- **Weather mapping:** NWS `shortForecast` and MET `symbol_code` are mapped onto the existing weather codes, so the nice/mixed/indoor, rough-weather and best-outdoor-window logic is unchanged. MET has no rain probability in compact, so it is estimated from the symbol and the precipitation amount.
- **Location search:** Photon (Komoot) first, then Nominatim (1 req/s, kept). Local-script and diacritic names work (São Paulo, Kraków, Ōsaka, Wānaka).
- **Worker caching for Nominatim and Overpass:** `/osm/nominatim/{search,reverse,lookup}` (24 h) and `/osm/overpass` (1 h, two mirrors, 12 s per mirror). The app goes through them when the Worker has them, and calls the services directly if the proxy errors.
- **Every weather source fails soft and loads independently.** The Places, Date night and Events tabs never wait on weather.
- **Footer:** OpenStreetMap copyright; NWS, MET Norway (CC BY 4.0) and Visual Crossing; Wikipedia; Ticketmaster; the free-events source; the commission note.
  - The Privacy link is hidden behind `SHOW_PRIVACY_LINK=false` until `privacy.html` ships.
  - No tips or donations button (Alex decided against one).
  - No analytics script or affiliate links were added.
- **`privacy.html`:** a draft, delivered separately and not linked yet.
- **Worker:** the CORS allowlist is unchanged. `deploy.sh` now also sets `VC_KEY` from env when present. **The Worker has not been redeployed.**

## v1.7 — 2026-10-29
- Results are now one card with tabs: 📍 Places of interest, 💕 Date night, 🎉 Events. Only the selected section shows, so no more scrolling past one section to reach the next.
  - Each tab shows a live count and a small spinner while it is still loading. The Events tab gets a dot when there are vibe-matched events for the date.
  - On phones (≤520px) the labels shorten to "Places / Date night / Events". The tab bar stays pinned at the top while you scroll through results.
  - Accessible: role=tablist/tab/tabpanel, aria-selected, aria-controls, and ←/→/Home/End keys. Swiping left/right on touch switches tabs; vertical scrolling still works.
  - The last tab you used is remembered (localStorage dd_tab), defaulting to Places.
  - "Surprise me" switches to the tab that holds its pick.
  - Each section's content, Show more, markets, holidays, free events and Ticketmaster work as before, and each still loads on its own.
- ✕ clear button inside the "Where" box (42×40px tap target, aria-label "Clear location"). It only shows when the box has text. Tapping it:
  - empties the box and the saved location (dd_loc), so a reload stays empty, and closes the suggestions
  - cancels place, weather, event, market and pending "Use my location" loads, so the old city's results never pop back in
  - resets everything to the empty state and puts the cursor in the box

## v1.6 — 2026-10-29
- Live Ticketmaster events for everyone, through a Cloudflare Worker proxy (worker/, "dilly-dally-events"), so the key stays server-side.
  EVENTS_PROXY_URL = https://dilly-dally-events.dilly-dally.workers.dev/events
- Ticketmaster order: the user's own pasted key (called directly) > built-in TICKETMASTER_KEY (empty) > proxy > hidden.
- Proxy errors show a short "temporarily unavailable" note; 429 shows the rate-limit message. Free badge, 401 message and vibe matching are unchanged.
- Ticketmaster and free-feed events are now merged by vibe score, with at most 3 of either in the first 5, so ticketed events are no longer buried under library listings.
- Requests are capped at 50 events.
- Worker: whitelisted params, radius ≤ 100, size ≤ 50, CORS only for avial0900.github.io and localhost/127.0.0.1, 15-min edge cache keyed without the key, JSON errors.

## v1.5.1 — 2026-10-28
- Public holidays: markets (open and unverified) and places with listed hours but no PH rule show "🎌 Holiday — hours may differ".
- Free events feed (data/free-events.json, 1,336 events): fetched after a 0.7s delay, off the critical path (15s timeout).
  Indexed once, so filtering takes about 1-3 ms per date change.
- Multi-day events (e.g. light displays) show on every day of their range with "runs through <date>"; midnight placeholder start times are hidden.
- Vibe matching hardened against noisy keyword tags: tags only count when the title agrees (e.g. "Computer Basics" is no longer
  "musical"/"romantic"); a category is re-checked against the title (e.g. "How To Use Libby" is not a concert, chess is not a sport);
  "outdoors" is ignored for indoor events; adult-only titles lose "family".
- Practical library services (tutoring, resume, Medicare, computer basics, ESL…) rank last and don't match vibes.
- Exact duplicate listings (same title, time and venue) are collapsed; the events list is capped at 5 with Show more.

## v1.5 — 2026-10-28
- 🧺 Markets open that day (in the events section): OSM marketplaces and farmers markets from Photon, Nominatim (with opening hours)
  and Overpass when it responds. Missing hours are filled in with one Nominatim lookup. Hard timeouts (25s total), never blocks
  other sections, never caches empty results.
- Built-in opening_hours parser (no 1.3 MB library): month/date ranges (e.g. "May-Oct Sa 07:30-12:20", "Apr 15-Nov 15: ..."),
  weekday ranges, nth weekday (Sa[1]), PH (uses the holiday data), off/closed, 24/7. Shows the hours for that day.
  Unparseable or missing hours are listed under "Hours unverified". Closed markets are only counted.
- Markets are free and family-friendly in vibe matching, and appear in Surprise me.
- Ticketmaster: keeps the built-in TICKETMASTER_KEY, plus a "⚙️ Ticketmaster key" setting at the bottom of the events section
  (stored in localStorage, with a link to the free registration). "Free" badge for $0 events; clear 401/429 messages.
- Free local events feed: reads ./data/free-events.json (5s timeout, cache-bust) and shows events within the radius on the chosen date with a
  Free badge, vibe-matched via category and tags, deduped against OSM markets. Missing or invalid file is ignored silently.
  Test file: data/free-events.sample.json (fake SAMPLE events, not shipped as free-events.json).

## v1.4.1 — 2026-10-28
- Places of interest ranking now uses category tiers that outrank mood and distance:
  1) museums, parks, libraries, galleries, gardens, nature, zoos/aquariums, historic sites/landmarks, viewpoints, trails, beaches, theaters, cinemas;
  2) other activities; 3) food & drink (restaurants, cafés, bars, breweries), still listed but below.
- New "foodie" mood chip: selecting it moves food & drink to the top.
- The first 5 places shown are diversified (1 per category first, then up to 2).
- Wikipedia classification fixes: pubs and city/town articles are no longer tagged as gardens/parks; statues are landmarks.
- Verified libraries come from Photon (amenity:library), Nominatim ("library") and Wikipedia.

## v1.4 — 2026-10-28
- Three sections in fixed order, each with a header, count, independent loading, 5 items + "Show more":
  📍 Places of interest · 💡 Date night ideas · 🎉 Happening on <date>.
- Date night ideas: 56 ideas tagged by mood/indoor-outdoor/cost/group size, filtered by mood, weather and budget,
  randomized with a 🔀 Shuffle button, each tied to the nearest matching real place with a Google Maps directions link.
- Events: public holidays on/near the selected date via Nager.Date (no key, CORS OK), e.g. Thanksgiving, Culture Day.
- "Find events" deep links for the date + mood keywords: Google, Eventbrite, Meetup, AllEvents, Ticketmaster, Bandsintown (US).
- Optional Ticketmaster Discovery API: set TICKETMASTER_KEY at the top of the script; hidden when empty.
  Events get mood/indoor/cost tags, image, time, venue, distance, price and a ticket link.
- "Surprise me" now picks from places, ideas and events.
- Geolocation now records the country code (used for holidays).
- Wikidata festivals evaluated and skipped (slow, no reliable dates).

## 2026-10-28 — v1.3.2
- Pressing Enter or tapping "Find activities" now uses what's typed in the location box: the top suggestion if one is showing, otherwise it looks the text up. Weather and places then reload together for that location. If nothing matches, it says "Couldn't find “…”".
- Weather and typical-weather results that arrive after the location has changed are thrown away, so two locations never mix.
- Place search counts as finished as soon as Photon is done. Overpass no longer holds anything up: it runs in the background, quietly merges in if it ever succeeds, and is skipped after 2 failures in a session.
- Location search: 400 ms debounce, Open-Meteo geocoding first; Nominatim only when Open-Meteo finds nothing, at most 1 request per second. Results are cached for the session.
- Fixed: locations ahead of the user's time zone (e.g. Tokyo) were stuck on "Loading weather…" because their forecast starts tomorrow. The view now moves to that location's first forecast day, without changing the saved date.
- Places now come from several sources at once, merged and de-duplicated; results appear as soon as any one of them answers:
  - Photon: 5 OpenStreetMap category lookups, 2 at a time, staggered, 18 s timeout, one jittered retry.
  - Wikipedia GeoSearch: English plus the local-language wiki, up to 10 km; notable places only, sorted into categories by title/description, with Wikipedia links.
  - Nominatim: 8 category searches inside the search area, at most 1 request per second, stops on HTTP 429/403.
  - Overpass: optional and never holds anything up.
- The "no places" error only appears if every source fails, and it names each one. A source still silent after 45 s is reported by name ("Photon: no response after 45s").
- No more Garden City default: the Garden City button is gone. On a first visit the location box is empty ("Type a city or address") with a friendly "Where are we headed?" prompt, and nothing loads until a location is picked. A location picked before is still remembered.
- Switching location resets the view to the saved date (or today), so a date moved forward for an ahead-of-time-zone city doesn't carry over to the next location.

## 2026-10-28 — v1.3.1 "Works anywhere, fast"
- Fixed: places never appeared on iPhone (live v1.2, Madison WI, 22 mi). v1.2 showed nothing until all 28 Photon keyword searches finished; each one could take up to 15 s plus a retry, so a slow or dropping phone connection meant several minutes on "Overpass unavailable — using Photon…" with only anywhere-ideas, and no error. English keywords ("museum", "park") also only matched names that fit them.
- Places now come from 5 Photon reverse lookups (osm_tag filters only, no keywords, nearest first, radius in km capped at 50, up to 50 results each), 2 at a time, staggered. This works for any language or script and isn't affected by the date line or the poles. Each group shows as soon as it arrives.
- Every request has a timeout (Photon 10 s, Overpass 8 s). Place loading stops after 45 s and shows whatever it has, with a message and a Retry button.
- Overpass failures no longer count as errors when Photon worked.
- Empty, failed or cut-short results are never cached. Zero places shows the reason plus "Try again, or a larger radius" with a Retry button.

## 2026-10-28 — v1.3 "Reliability pass"
- Based on the live v1.2 file (includes the site owner's fix: a cached place search returns before Photon starts).
- Photon runs one request at a time, most popular categories first (park, restaurant, café, museum, cinema…), with 300–420 ms of random spacing. Up to 2 retries with exponential backoff plus random jitter. Categories merged with several osm_tag filters per request: 21 queries, down from 28. Results appear as each query finishes.
- Overpass is opportunistic: one 8 s attempt on a single server, alternating servers between tries. It runs in parallel and never delays results. After 2 failures in a browser session it is skipped (sessionStorage). Overpass results replace matching Photon entries because they have more detail.
- Checked other no-key place sources: overpass.private.coffee timed out (20 s); maps.mail.ru Overpass allows the app's cross-site requests but returned 504. Neither added.
- Status shows "N places so far — still loading…" while results come in; finished results are cached for 1 hour.

## 2026-10-28 — v1.2 "Any date"
- Pick any date (today or later) with a date picker, plus quick buttons for the next 7 days. "Plans for <date>" heading; the date is saved and goes back to today if the saved date has passed.
- Weather: Open-Meteo 16-day forecast for today to +15 days. Beyond that: "Typical for this date (not a forecast)" from the Open-Meteo historical archive (±3-day window, ~10 years: average high/low, % of days with ≥1 mm rain, average wind), used for nice/mixed/indoor too. If that fails: "Weather unknown" (outdoor options not filtered), with the reason shown and a Retry button.
- Weekday deal patterns follow the selected date's weekday; deal search links mention the date.
- Season awareness (Southern Hemisphere months flipped): beaches, outdoor pools and theme parks rank lower in cold months; golf and mini golf lower in winter; farms lower outside Jun–Nov and higher Sep–Oct.
- Simple OpenStreetMap opening-hours check flags "Likely closed that day"; hours it can't read are ignored.
- Renamed to "Dilly-Dally" (tab title and header), tagline "What should we do?".
- Overpass: smaller query (QL timeout 20 s, at most 800 results), plain GET request, 22 s / 12 s timeouts per server; Photon runs in parallel as backup.
- Photon: 2 queries at a time with 250 ms gaps, one retry with a 1.5–2.5 s backoff.
- Place results cached in localStorage per location + radius for 1 hour.
- Footer credits the sources actually used (Overpass or Photon/OpenStreetMap, Open-Meteo forecast or archive, Open-Meteo Geocoding/Nominatim).
- Code kept safe for older Safari (no optional chaining or `??`).

