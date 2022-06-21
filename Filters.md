## Super Watercolor

<img width="453" alt="Screen Shot 2022-06-21 at 2 25 47 AM" src="https://user-images.githubusercontent.com/4501/174730854-389d9aac-8001-4b67-9dd5-cc3229c1a1eb.png">



    <svg xmlns="http://www.w3.org/2000/svg"> 
        <filter id="smudge" 
            color-interpolation-filters="sRGB"
            x="0" y="0" height="100%" width="100%">

                <feTurbulence baseFrequency="0.117"
                numOctaves="3" stitchTiles="stitch" result="colorNoise" />
                <feDisplacementMap in2="colorNoise" in="SourceGraphic"
                scale="11" xChannelSelector="A" yChannelSelector="A" result="displacement"/>

                <feBlend in="SourceAlpha"  in2="displacement" result="displaced" mode="multiply" />

                <feMerge >
                    <feMergeNode in="SourceGraphic"/>
                    <feMergeNode in="displaced"/>

                </feMerge>

        </filter>

        <filter id="aged" x="0" y="0" height="100%" width="100%" color-interpolation-filters="sRGB">
            
            <feTurbulence baseFrequency="0.03"
            numOctaves="2" stitchTiles="stitch" result="colorNoise" />

            <feColorMatrix in="SourceGraphic" result="aged" type="matrix" 
            values="1 0 0 0 0 
                    0 0.95 0 0 0 
                    0 0 0.8 0 0 
                    0 0 0 0.8 0"
            />

            <feComposite in="SourceGraphic" in2="colorNoise" result="dG" operator="in" />
            <feBlend in="aged" in2="dG" result="displaced" mode="overlay" />

        </filter>
    </svg>