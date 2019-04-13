ARhythm/
├ app.js                          // Entry point for the app
├─ js/
├── splashmenu.js                 // Splash Screen & Launch button for menu
├── main.js                       // AR Scene where all the Viro Components are rendered 
├── component/
│   ├── sounds.js                 // AR Initialization animation
│   └── beatlogic.js              // Buttons used in the bottom-left menu switching listview contents between Portals, Objects, Effect 
├── effects/
│   └── effects.js                // Post Processing effects and Particle Emitters list
├── model/
│   ├── EffectItems.js            // Data model for Effects
│   ├── ModelItems.js             // Data model for Models (Objects)
│   └── emitters
│       ├── GlowEmitter.js        // Particle Emitter for "flame" on top of birthday cake 
│       ├── ExplosionEmitter.js   // Particle Emitter for "smoke" coming out from Angry Emoji's ears 
│       └── ParticleEmitter.js    // Helper function to add above particle emitters to birthday cake and emoji models
├── redux/
│   ├── EffectsConstants.js
│   ├── LoadingStateConstants.js
│   ├── UIConstants.js
│   ├── actions
│   │   └── index.js              // Redux actions
│   └── reducers
│       ├── arobjects.js          // Redux store / reducers for Viro components in AR Scene
│       ├── index.js              // Combining arobjects.js and ui.js reducers
│       └── ui.js                 // Redux store / reducers for 2D UI components
└── res