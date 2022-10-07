

# 👀Analyseren 

Repository geforkt, na de voorbeelden gekeken die ik moest na maken, opzet van html was aanwezig opdracht was om de onderstaande afbeeldingen na te bouwen. Voorbeeld hieronder was verdeeld in 2 delen, 9 basic grid layout en 9 advanced grid layouts 


<img width="1183" alt="Screenshot 2022-10-06 at 12 57 25" src="https://user-images.githubusercontent.com/94745953/194296703-43fee985-2366-4367-8c8e-2fd66901e544.png">


# 🎨 Schetsen

  **✏️ 9 Basic Grid Layouts **
![IMG-0560](https://user-images.githubusercontent.com/94745953/194297316-1d8bb59b-8dfb-4d01-bb28-fab935dec790.jpg)

![IMG-0561](https://user-images.githubusercontent.com/94745953/194297275-8d207e42-629e-418b-ab20-348013df2fba.jpg)
![IMG-0562](https://user-images.githubusercontent.com/94745953/194297302-fc08f53a-4b9e-4bb0-b499-eec4202c1228.jpg)

**✏️ 9 Advanced Gird Layouts**

![IMG_0569](https://user-images.githubusercontent.com/94745953/194521145-e7a30bb3-e1bb-44ff-a2f0-9592929938fe.jpg)

![IMG_0570](https://user-images.githubusercontent.com/94745953/194521186-b63b83d4-ff19-4002-a325-a0ea14b9f5ad.jpg)

![IMG_0571](https://user-images.githubusercontent.com/94745953/194521215-731e72b8-609f-4ec0-b5d5-371e9c111cda.jpg)





# 🛠Bouwen 

### Uitleg CSS code  **

Html bestand was aanwezig hier heb ik alleen nog namen van alles grid areas toegevoegd zoals header, main, navaar, footer".

### 📌9 Basic layouts 1-9 :

Na dat ik deze opzet had gemaakt, heb ik vooral zitten schuiven met de waardes om alle andere basic layouts te krijgen. 

 
* body{

* display: grid;

* grid-template-coloums: (kolommen verticaal geteld) en (met "fr" bepaal je breedte);

* grid-template-row: (rijen horizontaal geteld) en (met "fr" bepaal je breedte);

* grid-template- areas: (dit bepaald waar blokken gaan staan)-  ("header header"= 2 kolommen) of ("header"= 1 kolom);


⭐️(onderstaand is om per blok/cell te definiëren) 

*  header{
* grid-area:header;}

* main{
* grid-area: main;}

* nav{
* grid-area: nav;}

*  footer{
*  grid-area: footer;}



⭐️(omdat ik de Grid les heb gemist, heb ik als bron: "CSS grid course van freeCodeCamp" doorgenomen)_


### Basic layout 1:
(https://github.com/ArexanK/the-client-layout-in-css/blob/main/src/basic/basic-layout-1.html)

### Basic Layout 2:

(https://github.com/ArexanK/the-client-layout-in-css/blob/main/src/basic/basic-layout-2.html)

### Basic Layout 3:

(https://github.com/ArexanK/the-client-layout-in-css/blob/main/src/basic/basic-layout-3.html)

### Basic layout 4:

(https://github.com/ArexanK/the-client-layout-in-css/blob/main/src/basic/basic-layout-4.html)

### Basic Layout 5:

(https://github.com/ArexanK/the-client-layout-in-css/blob/main/src/basic/basic-layout-5.html)

### Basic Layout 6:

(https://github.com/ArexanK/the-client-layout-in-css/blob/main/src/basic/basic-layout-6.html)

### Basic layout 7:

(https://github.com/ArexanK/the-client-layout-in-css/blob/main/src/basic/basic-layout-7.html)

### Basic Layout 8:

(https://github.com/ArexanK/the-client-layout-in-css/blob/main/src/basic/basic-layout-8.html)

### Basic Layout 9:

(https://github.com/ArexanK/the-client-layout-in-css/blob/main/src/basic/basic-layout-9.html)

### 📌 9 advanced layouts uitleg

### Advanced Layout 1:

(https://github.com/ArexanK/the-client-layout-in-css/blob/main/src/advanced/advanced-layout-1.html)

1. Display; grid;
2. grid-template-columns: 2fr 2fr;
3. grid-template-rows: 2fr 2fr 2fr 2fr;
4. grid-template-areas: ". header header" "nav nav ." ". main main" ". footer footer". ("." is voor witte vak)

(grid-area: header; nav; main; footer;)

***

### Advanced Layout 2:

nog maken 
***

### Advanced Layout 3:



(https://github.com/ArexanK/the-client-layout-in-css/blob/main/src/advanced/advanced-layout-3.html)
nog maken
***

### Advanced Layout 4:
Creëren van 4 blokken


1. Display; grid;
2. grid-template-columns: 4fr 4fr;
3. grid-template-rows: 4fr 4fr;
4. grid-template-areas: "nav header" "main footer";

⭐️ vervolgens gebruik gemaakt van bron: https://bennettfeely.com/clippy/ om met clip-path: polygon(waardes) de bovenste 2 blokken een schuine onderkant te geven en onderste 2 blokken schuine bovenkant. Vanuit de websites heb ik de waardes kunnen kopiëren nadat ik de blokken goed had gepositioneerd. 
 header {
1. grid-area: header; 
2. clip-path: polygon(0 0, 100% 0, 100% 73%, 0 87%);
        /* clip-path: polygon geeft een cell/blok een schuine bovenkant*/
      }
(https://github.com/ArexanK/the-client-layout-in-css/blob/main/src/advanced/advanced-layout-4.html)***

### Advanced Layout 5:
 nog maken
***

### Advanced Layout 6:

nog maken
***

### Advanced Layout 7:

nog maken
***


* Advanced Layout 8: 

nog maken

***

### Advanced Layout 9:



***



# 🖇 Integreren 

Ik ben begonnen met maken van 9 basic layouts vervolgens heb ik dit gepusht en commit. Daarna ben ik begonnen met 9 advanced layouts en opnieuw gepusht en commit.


# 🖥Testen

n.v.t





