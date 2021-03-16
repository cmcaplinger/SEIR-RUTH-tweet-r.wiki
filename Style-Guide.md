# Tweet-r CSS Style Guide
* Leads: Sandy, Mike, Caitlin
* [Interactive Wireframe Link](https://xd.adobe.com/view/8e378082-f5fd-4bf2-b51e-bf42a3d5945d-db64/?fullscreen&hints=off)

## Assignments
* Sandy: tweet card component (user picture, user name, timestamp, body, like, comment)
* Mike: form to create/edit/destroy tweets && profile page
* Caitlin: menu component && light vs dark mode (JS toggle)

## Mobile Dimensions
* Reference: iPhone 12 Pro Max
* Dimensions: 428px w x 926px h
* Side Gutter: 37px on each side

## Font
* Profile Name/Menu Text = [Oswald](https://fonts.google.com/specimen/Oswald?preview.text_type=custom)
* Body/Accents = [Questrial](https://fonts.google.com/specimen/Questrial?preview.text_type=custom#license)
![Font Sample](https://imgur.com/thD25fZ.png)

### Import Code

`<style>`
`@import url('https://fonts.googleapis.com/css2?family=Oswald&family=Questrial&display=swap');`
`</style>`

`font-family: 'Oswald', sans-serif;`
`font-family: 'Questrial', sans-serif;`

## Color
![https://coolors.co/0d1321-f1f7ed-91c7b1-ef8354-8884ff](https://imgur.com/4KPI8ys.png)

### Import Code

`/* CSS HEX */`
`--rich-black-fogra-29: #0d1321ff;`
`--mint-cream: #f1f7edff;`
`--turquoise-green: #91c7b1ff;`
`--mandarin: #ef8354ff;`
`--medium-slate-blue: #8884ffff;`

`/* CSS HSL */`
`--rich-black-fogra-29: hsla(222, 43%, 9%, 1);`
`--mint-cream: hsla(96, 38%, 95%, 1);`
`--turquoise-green: hsla(156, 33%, 67%, 1);`
`--mandarin: hsla(18, 83%, 63%, 1);`
`--medium-slate-blue: hsla(242, 100%, 76%, 1);`

`/* SCSS HEX */`
`$rich-black-fogra-29: #0d1321ff;`
`$mint-cream: #f1f7edff;`
`$turquoise-green: #91c7b1ff;`
`$mandarin: #ef8354ff;`
`$medium-slate-blue: #8884ffff;`

`/* SCSS HSL */`
`$rich-black-fogra-29: hsla(222, 43%, 9%, 1);`
`$mint-cream: hsla(96, 38%, 95%, 1);`
`$turquoise-green: hsla(156, 33%, 67%, 1);`
`$mandarin: hsla(18, 83%, 63%, 1);`
`$medium-slate-blue: hsla(242, 100%, 76%, 1);`

`/* SCSS RGB */`
`$rich-black-fogra-29: rgba(13, 19, 33, 1);`
`$mint-cream: rgba(241, 247, 237, 1);`
`$turquoise-green: rgba(145, 199, 177, 1);`
`$mandarin: rgba(239, 131, 84, 1);`
`$medium-slate-blue: rgba(136, 132, 255, 1);`

`/* SCSS Gradient */`
`$gradient-top: linear-gradient(0deg, #0d1321ff, #f1f7edff, #91c7b1ff, #ef8354ff, #8884ffff);`
`$gradient-right: linear-gradient(90deg, #0d1321ff, #f1f7edff, #91c7b1ff, #ef8354ff, #8884ffff);`
`$gradient-bottom: linear-gradient(180deg, #0d1321ff, #f1f7edff, #91c7b1ff, #ef8354ff, #8884ffff);`
`$gradient-left: linear-gradient(270deg, #0d1321ff, #f1f7edff, #91c7b1ff, #ef8354ff, #8884ffff);`
`$gradient-top-right: linear-gradient(45deg, #0d1321ff, #f1f7edff, #91c7b1ff, #ef8354ff, #8884ffff);`
`$gradient-bottom-right: linear-gradient(135deg, #0d1321ff, #f1f7edff, #91c7b1ff, #ef8354ff, #8884ffff);`
`$gradient-top-left: linear-gradient(225deg, #0d1321ff, #f1f7edff, #91c7b1ff, #ef8354ff, #8884ffff);`
`$gradient-bottom-left: linear-gradient(315deg, #0d1321ff, #f1f7edff, #91c7b1ff, #ef8354ff, #8884ffff);`
`$gradient-radial: radial-gradient(#0d1321ff, #f1f7edff, #91c7b1ff, #ef8354ff, #8884ffff);`




