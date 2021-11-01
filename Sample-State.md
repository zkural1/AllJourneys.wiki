## Sample State
```javascript
{
    entities: {
        users: {
            1: {
                id: 1,
                firstname: "Zeki",
                lastname: "Kural",
                email: "zeki@kural.com",
            },
            2: {
                id: 2,
                firstname: "Gigi",
                lastname: "Hsueh",
                email: "gigi@hsueh.com"
            }, 
            3: {
                id: 3,
                firstname: "Bill",
                lastname: "West",
                email: "bill@west.com"
            }
        },
        parks: {
            1: {
                id: 1,
                name: "Joshua Tree National Park",
                description: "Joshua Tree Wilderness was established in 1976 by The United States Congress and was later expanded by the California Desert Protection Act of 1994. Today the park  is managed by the National Parks Service and covers a total of 594,502 acres of  California desert   The park extended north into the Pinto Mountains, northeast into the Coxcomb Mountains, southeast into the Eagle Mountains, and southwest into the Little San Bernardino Mountains.",
                contact: "760-367-5500",
                parkType: "national",
                lng: 33.868311460195976, 
                lat: -115.91014083170826
            },
            2: {
                id: 2,
                name: "Zion National Park",
                description: "Zion National Park is a unique landscape with high cliffs, narrow gorges and a beautiful view. The park has many famous walks. Angels Landing is an intense switchback trail with truly spectacular views from the top of the canyon. Another famous hike is the unique Narrows "Trail", a very long hike through a river that lies between a steep gorge. Other notable trails include the East Rim Trail to the park's highest point, the Slot Canyon Subway Trail, and the family-friendly but equally beautiful Kayenta Trail. There's also the paved Emerald Pools Trail and the more challenging West Rim Trail for backpackers.",
                contact: "435-772-3256",
                parkType: "national",
                lng: 37.29306304412152,
                lat: -113.0247006803101
            }
            3: {
                id: 3,
                name: "Rocky Mountain National Park",
                description: "Rocky Mountain National Park is one of the most popular natural parks featuring 76 mountains each over 10 thousand feet high. Equally enjoyable on foot or from your car, there are four separate ecosystems: montane, subalpine, alpine tundra, and riparian. Each has its own wildlife, beautiful scenery including alpine lakes, fantastic summits, and stunning views. ",
                contact: "970-586-1206",
                parkType: "national",
                lng: 40.34175052415333,
                lat: -105.68747014865325
            }
        },
        hikes: {
            1: {
                id: 1,
                name: "Barker Dam Nature Trail",
                summary: "Barker Dam Nature Trail is a 1.3 mile heavily trafficked loop trail located near Joshua Tree, California that features beautiful wild flowers and is good for all skill levels. The trail is primarily used for hiking, walking, and nature trips and is accessible year-round.",
                difficulty: "easy",
                distance: 1.3,
                routeType: "loop",
                parkId: 1,
                lng: 34.02517056446297, 
                lat: -116.1421382455961,
                elevation_gain: 62
            },
            2: {
                id: 2,
                name: "East Temple Saddle Trail",
                summary: "East Temple Saddle Trail is a 2.7 mile moderately trafficked loop trail located near Springdale, Utah that features beautiful wild flowers and is rated as difficult. The trail is primarily used for hiking and is best used from March until October.",
                difficulty: "hard",
                distance: 2.7,
                routeType: "loop",
                parkId: 2,
                lng: 37.2207224407154,
                lat: -112.94884378198665
            },
            3: {
                id: 3,
                name: "Angels Landing Trail",
                summary: "Angels Landing Trail is a 4.4 mile heavily trafficked out and back trail located near Springdale, Utah that features a river and is rated as difficult. The trail is primarily used for hiking and nature trips and is best used from February until October.",
                difficulty: "hard",
                distance: 4.4,
                routeType: "out and back",
                parkId: 2,
                lng: 37.2717794289404, 
                lat: -112.95006190136584
            }
            4: {
                id: 4,
                name: "Emerald Lake Trail",
                summary: "Emerald Lake Trail is a 3.2 mile heavily trafficked out and back trail located near Estes Park, Colorado that features a lake and is rated as moderate. The trail is primarily used for hiking and snowshoeing and is best used from June until October.",
                difficulty: "moderate",
                distance: 3.2,
                routeType: "out and back",
                parkId: 3,
                lng: 40.30990260645311,
                lat:  -105.66875236999473
            }
            5: {
                id: 5,
                name: "Dream Lake Trail",
                summary: "Dream Lake Trail is a 2 mile heavily trafficked out and back trail located near Estes Park, Colorado that features a lake and is good for all skill levels. The trail is primarily used for hiking and snowshoeing and is best used from April until November.",
                difficulty: "easy",
                distance: 2.0,
                routeType: "out and back",
                parkId: 3,
                lng: 40.30929560736859,
                lat:  -105.65912107918986
            }
        },
        reviews: {
            1: {
                id: 1,
                rating: 5,
                activityDate: "2021-08-20",
                reviewText: "Loved this hike! Had a great time.",
                userId: 1,
                hikeId: 4,
            },
            2: {
                id: 2 ,
                rating: 3,
                activityDate: "2021-10-10",
                reviewText: "I kept slipping on the muddy trail...",
                userId: 3,
                hikeId: 5,
            }
        }, 
        photos: {
            7: {
                id: 7,
                photoDate: "2021-10-16",
                caption: "Look at this view!",
                userId: 2,
                hikeId: 5
            }
        }
    },
    ui: {
        loading: true/false
    },
    errors: {
        session: ["Incorrect username or password"],
        reviewForm: ["Exceeded review character limit"]
    },
    session: { currentUserId: 1 }
}


```