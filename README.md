# Kareem Ahmed

## About:

I am a software engineering major with a minor in UI/UX. I am a 4th year right now. I love to snowboard and love the eagles

## Topic:

My website would be completing a protoype project I did months ago. It is a all in one transit app where you can track all the ways to travel to one place without switching apps every second. You can buy an uber or lyft from it too.

## Who it's for / how to run it

Roam is for people going out in the city with friends. Instead of jumping between Uber, Lyft, Maps and group chats, you can see where your friends are, find events, and compare rides all in one app. It's made for phones.

Live site: https://uxid231-ka977.vercel.app/index.html

## AI USE:

The policy is that we are allowed during development between check ins and declare any use of AI tools.

I used Claude for help on this project. Here's everywhere I left an "AI helped me" comment in my CSS:

- the back button on sign in and sign up. I kept getting an error and AI fixed it by changing `.auth-page` to `main >` (`main > .icon-button`)
- the fade on the welcome page photo. I took notes in the comments cause I feel like I'll use this again (`.welcome-hero::after`)
- putting my friends on the map on the friends page (`.friends-map`, `.friend-pin`)
- the plan badge and avatar circles on the account page (`.plan-badge`, `.avatar`)
- the settings list (`.settings-list`)
- the chips on the home page (`.chip`)
- `object-fit: cover` on the map (`.map-img`)
- the round back button (`.icon-button`)
- the bottom sheet on the where to page (the part that goes over the map) (`.sheet`)
- the on/off switch for sharing my trip (`.switch`)
- the live pill on the live trip page (`.live-pill`)

Other stuff AI helped with that isn't in a comment:

- it redesigned my old prototype so I had something to follow when coding the pages
- it shrank my images and made them webp so the site loads faster
- it helped me find a bunch of bugs like typos in class names, rules being in the wrong order, and stuff overlapping. it explained the fixes so I actually understood them
- it gave me ideas for the welcome page heading and logo
- helped me format my code make it look more clean too

Some of the prompts i used:

- "how would we make a placeholder for the accounts profile pic"
- "is it still possible to put the icons of our friends on the map"
- "im trying to add the back arrow into sign in and sign up but now the arrow is ontop of welcome back"
- "we gotta optimize the images how would we do that to all of our images"
