let player = {
    level:1,
    xp:0,
    coins:0,
    workouts:0,
    pet:"None"
};

let bossHP = 100;

function updateUI(){

    document.getElementById("level").textContent = player.level;
    document.getElementById("xp").textContent = player.xp;
    document.getElementById("coins").textContent = player.coins;
    document.getElementById("workouts").textContent = player.workouts;
    document.getElementById("bossHP").textContent = bossHP;
    document.getElementById("pet").textContent = player.pet;
}

function completeWorkout(){

    player.workouts++;
    player.xp += 20;
    player.coins += 10;

    bossHP -= 10;

    if(player.xp >= player.level * 100){
        player.level++;
    }

    if(bossHP <= 0){

        alert("🎉 Boss Defeated!");

        bossHP = 150;

        if(player.pet === "None"){
            player.pet = "Wolf";
        }

        player.coins += 100;
    }

    updateUI();
}

function buyShirt(){

    if(player.coins >= 50){
        player.coins -= 50;
        document.getElementById("shopMessage").textContent =
            "You bought a shirt!";
    } else {
        document.getElementById("shopMessage").textContent =
            "Not enough coins!";
    }

    updateUI();
}

updateUI();
