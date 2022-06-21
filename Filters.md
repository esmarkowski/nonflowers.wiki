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


# Painterly 
<img width="478" alt="Screen Shot 2022-06-21 at 3 26 22 AM" src="https://user-images.githubusercontent.com/4501/174741151-1f9bb395-4a97-4f52-b772-058ad9aebcea.png">

    <svg xmlns="http://www.w3.org/2000/svg"> 
        <filter id="smudge" 
            color-interpolation-filters="sRGB"
            x="0" y="0" height="100%" width="100%">

                <feTurbulence baseFrequency="0.99"
                numOctaves="3" stitchTiles="stitch" result="colorNoise" />
                <feDisplacementMap  in2="colorNoise" in="SourceGraphic"
                scale="8" xChannelSelector="A" yChannelSelector="A" result="displacement"/>


                <feComposite in="displaced" in2="SourceGraphic" result="dG" operator="atop" />
                <feMerge >
                    <feMergeNode in="SourceGraphic"/>
                    <feMergeNode in="dG"/>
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