<script>
export default {
    methods: {
        scrollToTop(){
            window.scrollTo(0,0);
        },
        gotoHome(){
            this.scrollToTop();
            this.$router.push('/')
        },
    },  
}
</script>

<template>
    <main>
        <div class="heading-container">
            <h1 style="font-family: Retro Computer; color:greenyellow">My Profile</h1>
        </div>
        <div class="back-button-container">
            <button @click="gotoHome" style="all: unset;">
                <article class="home-text" style="width: 350px;">
                    <p class="extra-text" style="text-align: center;"> << Back to the homepage</p>
                </article>
            </button>
        </div>
        <div class="container-description" style="text-align: left;">
            <article> 
                <img class="img-left" src="/src/assets/images/MyProfile_images/RayanLem.png">
                <h2 class="container-description-header">About Me</h2>
                <div class="text-wrapper">
                    <p class="container-description-text"> 
                        Hi, my name is Ryan Lim. A graduate from the course of BS-IS also known as Bachelor of Science Major in Information Systems in De La Salle College of St. Benilde. 
                    </p>
                    <br>
                    <p class="container-description-text"> 
                        Outside of that I’m someone who’s quite fond of using computers in this case laptops (sometimes desktops), a bit of programming, and playing video games.
                    </p>
                    <br>
                    <p class="container-description-text"> 
                        I try to balance both productivity and leisure. 
                        As it helps me not only be productive but also have fun from time to time.
                    </p>
                    <br>
                </div>
            </article>
        </div>
        <div class="container-description" style="text-align: left;">
            <article> 
                <img class="img-left" src="/src/assets/images/MyProfile_images/computer_icon.png">
                <h2 class="container-description-header">Skills and Interests</h2>
                <div class="text-wrapper">
                    <p class="container-description-text"> 
                        In terms of technology itself, I’ve always been amazed on how they are used for everyday activities and how they're capable of providing you both productivity and entertainment.
                    </p>
                    <br>
                    <p class="container-description-text"> 
                        This is why I’ve decided to try coding, as it shows me what intricacies are hidden from the user that allow the system to work in such ways fascinates me.
                        Which eventually lead to my course choise which was Information Systems. 
                        With coding being done as well, it shows me what intricacies are hidden from the user that allow the system to work in such ways fascinates me. 
                    </p>
                    <br>
                    <p class="container-description-text"> 
                        Alright, here’s tech stacks I’ve had experience (mainly still on the fundamentals) in:
                    </p>
                    <br>
                    <p class="container-description-text">
                        <span style="color: greenyellow;">Front-end Development:</span>
                        •	JavaScript
                        •	Vue.js
                        •	HTML
                        •	CSS
                        •	React
                        •	Tailwind CSS
                        <br>
                        <br>
                        <span style="color: greenyellow;">Back-end Development:</span>
                        •	C#
                        •	Java
                        •	Node.js
                        •	Microsoft SQL
                        •	Supabase
                        <br>
                        <br>
                        <span style="color: greenyellow;">Other recent tech stacks I’ve picked up on:</span>
                        •	Python
                        <br>
                        <br>
                        <span style="color: greenyellow;">Miscellaneous:</span>
                        •   Microsoft Office
                    </p>
                </div>
            </article>
        </div>
        <div class="container-description" style="text-align: left;">
            <article> 
                <img class="img-left" src="/src/assets/images/MyProfile_images/game_controller_pixel_icon.png">
                <h2 class="container-description-header">Hobbies</h2>
                <div class="text-wrapper">
                    <p class="container-description-text"> 
                        Currently just remaking a game I made in college from Visual Studio 2019 to Unity to 
                        see what it’s like to make a game on an actual game engine.
                    </p>
                    <br>
                    <p class="container-description-text"> 
                        I also like gaming quite a bit.
                        Some notable mentions are games like Minecraft, Terraria, GTAV, 
                        and more recently I've came back to, Warframe.  
                    </p>
                    <br>
                    <p class="container-description-text"> 
                        If you're interested, you can check these games out by clicking on one of the options below;
                    </p>
                    <br>
                    <p class="container-description-text"> 
                        <a class="minecraft" href="https://www.minecraft.net/en-us" target="_blank">Minecraft</a>
                        <span> \ </span> 
                        <a class="terraria" href="https://terraria.org/" target="_blank">Terraria</a> 
                        <span> \ </span> 
                        <a  class="gtav" href="https://www.rockstargames.com/gta-v" target="_blank">GTAV</a>
                        <span> \ </span> 
                        <a  class="warframe" href="https://www.warframe.com/" target="_blank">Warframe</a>
                    </p>
                </div>
            </article>
        </div>
        <div class="back-button-container">
            <button @click="gotoHome" style="all: unset;">
                <article class="home-text" style="width: 350px;">
                    <p class="extra-text" style="text-align: center;"> << Back to the homepage</p>
                </article>
            </button>
        </div>
    </main>
</template>