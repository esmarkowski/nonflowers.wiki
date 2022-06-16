
## Flowering Plants
Seed used in example: `1655346200829`
### Flowers


### flowerOpenCurve

![animation-18](https://user-images.githubusercontent.com/4501/174004222-3494eafa-af03-404f-bbb3-8b98c4617703.png)

> curveCoeff0 - curveCoeff4

#### flowerColor

see `flowerColorCurve`

### flowerColorCurve

**curveCoeff00**

![animation-20-curve00](https://user-images.githubusercontent.com/4501/174007376-96f82e99-3c3e-477e-a2a7-3c5e491eee36.png)

**curveCoeff02**

![animation-20-curve02](https://user-images.githubusercontent.com/4501/174007379-49f42d3d-8859-42ea-b2fc-20df1b3ee249.png)



#### flowerChance
Does nothing.

#### flowerLength
_50.867 -> 60 -> 70_

![animation-2](https://user-images.githubusercontent.com/4501/173984429-0dd89c72-ec22-48b7-8343-1c4405b39b59.png)


#### flowerWidth

![animation-3](https://user-images.githubusercontent.com/4501/173985498-ba7bc28e-5770-4fe8-a80a-916b90a563b0.png)

> Banding Range: [15-21]
Anything below or above changes the species of the plant. 

For example: A value of 22 produces a similar plant

![1655346200829- Beautiful Willow](https://user-images.githubusercontent.com/4501/173985704-63c1cffc-25c3-44f4-b581-b7e7f9913940.png)


#### flowerPetal

![animation-4](https://user-images.githubusercontent.com/4501/173986779-4f0959d8-0e7f-4f78-a0e4-7434c2271637.png)

Tied to `flowerWidth`
Math.round(mapval(PAR.flowerWidth,5,50,10,3))

> Banding Range: [7.010-8.000]

#### innerLength

![animation-5](https://user-images.githubusercontent.com/4501/173987674-1ab35bf1-58a2-4fd6-8b44-5abdb1e8d4c0.png)

> Range: Unlimited!

#### innerWidth

Does nothing.

#### innerColor

![animation-6](https://user-images.githubusercontent.com/4501/173989346-9e05679c-3d1d-4ca9-b2d4-287a7cbee511.png)


> PAR.innerColor = {max:[56.876858472356915, 0.6794571303320864, 0.8808674960240792, 0.9454812634902758],
          min: [26.876858472356915, 0.9681678051837611, 0.925441651833387, 0.7804628089874162]}

#### pedicelLength

Does nothing.

### Stems
#### stemWidth

![animation-7](https://user-images.githubusercontent.com/4501/173989868-149cfbf3-bb70-4551-b7ad-7c5f456d8770.png)

> Range: Unlimited!


#### stemBend

![animation-6](https://user-images.githubusercontent.com/4501/173990343-908e721f-aa1f-451f-a829-09a08003e769.png)

`4 -> 6 -> 10 -> 20`

> Range: Unlimited!

#### stemLength

![animation-6](https://user-images.githubusercontent.com/4501/173991288-699e5d52-7489-429b-8f2e-1f7150c5152d.png)


379.535
#### stemCount

Density. Changes species but appearance is the same, just with more or less stems. 

![animation-6](https://user-images.githubusercontent.com/4501/173992578-48c476d2-c389-449d-9440-d7ec219b6ebb.png)


`4 -> 7 -> 9 -> 12`


### Sheath
#### sheathLength

![animation-7](https://user-images.githubusercontent.com/4501/173993316-36a4f894-ed16-4680-8d23-ab885340d3c6.png)


`50 -> 76.645 -> 80 -> 90``

#### sheathWidth


![animation-8](https://user-images.githubusercontent.com/4501/173993845-7d20a763-24ca-41a5-8b8d-3ccfaac39839.png)



`6 -> 10 -> 14.706 -> 20`

### Shoots
#### shootCount

![animation-9](https://user-images.githubusercontent.com/4501/173995270-a1a88f63-0fcb-4452-925e-a5415a8b9338.png)


`3.008 -> [3.208 -> 3.408 -> 3.708] -> 4.400 `

#### shootLength

_100.684 -> 153.212_

![animation](https://user-images.githubusercontent.com/4501/173982790-3877310a-64a2-495d-899a-259343657d31.png)




### Leaves
#### leafPosition

![animation-10](https://user-images.githubusercontent.com/4501/173995763-3a73a887-4fba-48ff-8275-728f56acaf34.png)


> 1.000 || 2.000

Values outside of this range have no effect.

#### leafLength
Requires `leafChance` > 0

![animation-12](https://user-images.githubusercontent.com/4501/173997691-6c6e2d57-e3c7-404e-87d2-dd9f57dac4e6.png)


`10 -> 20 -> 30 -> 40 -> 50 -> 60`

>  normRand(30,100)

#### leafWidth
Requires `leafChance` > 0

![animation-13](https://user-images.githubusercontent.com/4501/173998571-50aa850e-81f8-46d6-b1f3-3998f08a20e9.png)



`2 -> 5 -> 8 -> 13.124 -> 18 -> 22`


#### leafChance

![animation-11](https://user-images.githubusercontent.com/4501/173996853-5fbc645b-d382-4778-82ac-3bb74b224114.png)


`0 -> 0.050 -> 0.1 -> 0.4 -> 1.0`

        PAR.leafChance = randChoice([0, normRand(0,0.1), normRand(0,0.1)])

#### leafType

The first element is the only one that appears to have any noticeable effect. 

![animation-14](https://user-images.githubusercontent.com/4501/174000143-dded73f2-f79a-4ab4-b546-1361c2cf2cc1.png)


![animation-15](https://user-images.githubusercontent.com/4501/174000238-57e5252f-a28d-44a3-9f67-bcdb8afed982.png)


[1-3,1,1]


        PAR.leafType = randChoice([
          [1,randint(2,5)],
          [2,randint(3,7),randint(3,8)],
          [2,randint(3,7),randint(3,8)],
        ])

#### leafColor

![animation-16](https://user-images.githubusercontent.com/4501/174001519-10ce4603-a16b-4ecd-9e26-98fbea62186e.png)


### Branches
Branches aren't affecting for flowering plants.

#### branchWidth
#### branchTwist
#### branchDepth
#### branchFork
#### branchColor