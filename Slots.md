**Our slots are a bit advanced!**
***
Let's say we add 1 gold block to our GUI:
>```YML
>contents:
>  'gold-block':
>    material: GOLD_BLOCK
>    slots:
>    - '0'
>```
This will look like so:
>![Tutorial-1](https://user-images.githubusercontent.com/79672154/175131857-69848dcd-47f3-4443-ab8a-ea789298793e.png)

If we want to move it down, we add a y position!
>```YML
>contents:
>  'gold-block':
>    material: GOLD_BLOCK
>    slots:
>    - '0;1'
>```
>![Tutorial-2](https://user-images.githubusercontent.com/79672154/175132152-33dc05af-5aa4-4265-9837-fda70e4bca3b.png)

Not only this, we can add it in multiple positions!
>```YML
>contents:
>  'gold-block':
>    material: GOLD_BLOCK
>    slots:
>    - '0;1'
>    - '0;3'
>```
>![Tutorial-3](https://user-images.githubusercontent.com/79672154/175132511-8a1ab9ba-6904-4689-a2c1-803bf165df2e.png)

Now, lets say we want to add a filler!
>```YML
>contents:
>  'gold-block':
>    material: GOLD_BLOCK
>    slots:
>    - '0,8;0,5'
>```
>![Tutorial-4](https://user-images.githubusercontent.com/79672154/175132751-f278f5df-f22d-42a5-96e4-10d1106f3ae6.png)

If we wanted to split it...
>```YML
>contents:
>  'gold-block':
>    material: GOLD_BLOCK
>    slots:
>    - '0,8;0,1'
>    - '0,8;4,5'
>```
>![Tutorial-5](https://user-images.githubusercontent.com/79672154/175133032-7db0c9fe-fd0d-48a9-8652-11297eee8ba1.png)

If we have a filler, how can we add another item?
> Items further down have a higher priority, since they are added to the GUI in order!
>```YML
>contents:
>  'gold-block':
>    material: GOLD_BLOCK
>    slots:
>    - '0,8;0,5'
>  'diamond-block':
>    material: DIAMOND_BLOCK
>    slots:
>    - '3;3'
>```
>![Tutorial-6](https://user-images.githubusercontent.com/79672154/175133464-26019245-c436-467b-b84f-2e51f1bf4fbf.png)