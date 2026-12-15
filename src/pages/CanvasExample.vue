<script setup>
import { onMounted, onUnmounted, ref } from 'vue';

// Basic usage (tunnis tehtud)
// Drawing shapes
const shapesCanvas = ref(null);

function drawShapes() {
    /** @type {CanvasRenderingContext2D} */
    const ctx = shapesCanvas.value.getContext("2d");

    // Ristkülikud: fillRect, strokeRect, clearRect
    ctx.fillStyle = "royalblue";
    ctx.fillRect(10, 10, 100, 80);
    ctx.clearRect(35, 35, 50, 30);
    ctx.strokeStyle = "black";
    ctx.strokeRect(40, 40, 40, 20);

    // Kolmnurk: beginPath, moveTo, lineTo, closePath
    ctx.fillStyle = "orange";
    ctx.beginPath();
    ctx.moveTo(150, 90);
    ctx.lineTo(210, 10);
    ctx.lineTo(270, 90);
    ctx.closePath();
    ctx.fill();
    ctx.stroke();

    // Kaared: naerunägu (arc)
    ctx.fillStyle = "gold";
    ctx.beginPath();
    ctx.arc(340, 50, 40, 0.25 * Math.PI, 1.75 * Math.PI);
    ctx.lineTo(340, 50);
    ctx.closePath();
    ctx.fill();
    ctx.stroke();

    // Kaared: arc kõigi nelja veerandiga (täis ja joonega)
    for (let i = 0; i < 4; i++) {
        for (let j = 0; j < 3; j++) {
            ctx.beginPath();
            const x = 440 + j * 50;
            const y = 25 + i * 25;
            const startAngle = 0;
            const endAngle = Math.PI + (Math.PI * j) / 2;
            const counterclockwise = i % 2 !== 0;
            ctx.arc(x, y, 10, startAngle, endAngle, counterclockwise);
            if (i > 1) {
                ctx.fill();
            } else {
                ctx.stroke();
            }
        }
    }

    // Ruutkõver (quadraticCurveTo) - jutumull
    ctx.fillStyle = "white";
    ctx.beginPath();
    ctx.moveTo(20, 230);
    ctx.quadraticCurveTo(10, 230, 10, 210);
    ctx.quadraticCurveTo(10, 180, 40, 180);
    ctx.quadraticCurveTo(100, 180, 100, 210);
    ctx.quadraticCurveTo(100, 240, 50, 240);
    ctx.quadraticCurveTo(40, 255, 20, 260);
    ctx.quadraticCurveTo(25, 245, 20, 230);
    ctx.fill();
    ctx.stroke();

    // Bézier' kõver (bezierCurveTo) - süda
    ctx.fillStyle = "crimson";
    ctx.beginPath();
    ctx.moveTo(200, 200);
    ctx.bezierCurveTo(200, 197, 195, 185, 175, 185);
    ctx.bezierCurveTo(147, 185, 147, 222, 147, 222);
    ctx.bezierCurveTo(147, 240, 167, 262, 200, 280);
    ctx.bezierCurveTo(233, 262, 253, 240, 253, 222);
    ctx.bezierCurveTo(253, 222, 253, 185, 225, 185);
    ctx.bezierCurveTo(210, 185, 200, 197, 200, 200);
    ctx.fill();

    // Path2D: tee, mida saab uuesti kasutada
    const rect = new Path2D();
    rect.rect(300, 190, 60, 60);
    const circle = new Path2D();
    circle.arc(390, 220, 30, 0, 2 * Math.PI);
    const smile = new Path2D("M 430 220 A 30 30 0 1 0 490 220");
    ctx.fillStyle = "seagreen";
    ctx.fill(rect);
    ctx.fillStyle = "tomato";
    ctx.fill(circle);
    ctx.lineWidth = 4;
    ctx.stroke(smile);
    ctx.lineWidth = 1;
}

onMounted(() => {

    const canvas = document.getElementById("canvas");
    /** @type {CanvasRenderingContext2D} */
    const ctx = canvas.getContext("2d");

    ctx.fillStyle = "green";
    ctx.fillRect(10, 10, 150, 100);
    ctx.beginPath();
    ctx.arc(200, 200, 40, 0, 2 * Math.PI);
    ctx.stroke();

    drawShapes();
});

</script>
<template>
    <h2 class="title is-4">Basic usage</h2>
    <canvas id="canvas" width="1400" height="600"></canvas>

    <h2 class="title is-4">Drawing shapes</h2>
    <canvas ref="shapesCanvas" width="560" height="300"></canvas>
</template>
<style scoped>
    canvas {
        border: 1px black solid;
    }
</style>
