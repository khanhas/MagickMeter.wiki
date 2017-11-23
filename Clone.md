## _Parameters:_ 
>  Clone **ImageName**  

Duplicate a composed image. `ImageName` index has to be lower than current image index.

`Image4 = Clone Image3 | Move 300,0` <- ✔️ Valid clone.  
`Image2 = Clone Image5 | Move 0,300` <- ❌ Invalid clone.  