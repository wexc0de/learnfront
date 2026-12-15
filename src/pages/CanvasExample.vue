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

// Applying styles and colors
const stylesCanvas = ref(null);

function drawStyles() {
    /** @type {CanvasRenderingContext2D} */
    const ctx = stylesCanvas.value.getContext("2d");

    // Värvid: fillStyle ja strokeStyle (rgb, hex, nimi)
    for (let i = 0; i < 6; i++) {
        for (let j = 0; j < 6; j++) {
            ctx.fillStyle = `rgb(${Math.floor(255 - 42.5 * i)}, ${Math.floor(255 - 42.5 * j)}, 0)`;
            ctx.fillRect(j * 25, i * 25, 25, 25);
        }
    }
    ctx.strokeStyle = "#333";
    ctx.lineWidth = 2;
    for (let i = 0; i < 6; i++) {
        ctx.strokeStyle = `hsl(${i * 60}, 80%, 45%)`;
        ctx.strokeRect(170 + i * 8, 10 + i * 8, 100 - i * 16, 100 - i * 16);
    }

    // Läbipaistvus: globalAlpha ja rgba
    ctx.fillStyle = "#4b9cd3";
    ctx.fillRect(300, 10, 80, 80);
    ctx.globalAlpha = 0.5;
    ctx.fillStyle = "#e5484d";
    ctx.fillRect(340, 40, 80, 80);
    ctx.globalAlpha = 1;
    ctx.fillStyle = "rgba(0, 160, 0, 0.4)";
    ctx.fillRect(320, 70, 80, 60);

    // Joone stiilid: lineWidth, lineCap, lineJoin, setLineDash
    ctx.strokeStyle = "black";
    const caps = ["butt", "round", "square"];
    for (let i = 0; i < 3; i++) {
        ctx.lineWidth = 14;
        ctx.lineCap = caps[i];
        ctx.beginPath();
        ctx.moveTo(460 + i * 40, 20);
        ctx.lineTo(460 + i * 40, 100);
        ctx.stroke();
    }
    ctx.lineCap = "butt";
    const joins = ["round", "bevel", "miter"];
    for (let i = 0; i < 3; i++) {
        ctx.lineJoin = joins[i];
        ctx.lineWidth = 10;
        ctx.beginPath();
        ctx.moveTo(10, 190 + i * 40);
        ctx.lineTo(40, 160 + i * 40);
        ctx.lineTo(70, 190 + i * 40);
        ctx.lineTo(100, 160 + i * 40);
        ctx.lineTo(130, 190 + i * 40);
        ctx.stroke();
    }
    ctx.lineJoin = "miter";
    ctx.lineWidth = 3;
    ctx.setLineDash([10, 5]);
    ctx.strokeRect(160, 160, 100, 80);
    ctx.setLineDash([]);

    // Gradiendid: createLinearGradient ja createRadialGradient
    const linear = ctx.createLinearGradient(290, 160, 290, 260);
    linear.addColorStop(0, "#ff7e5f");
    linear.addColorStop(1, "#6a11cb");
    ctx.fillStyle = linear;
    ctx.fillRect(290, 160, 100, 100);

    const radial = ctx.createRadialGradient(450, 210, 5, 450, 210, 50);
    radial.addColorStop(0, "white");
    radial.addColorStop(0.5, "gold");
    radial.addColorStop(1, "rgba(255, 140, 0, 0)");
    ctx.fillStyle = radial;
    ctx.fillRect(400, 160, 100, 100);

    // Mustrid: createPattern (väike lõuend mustrina)
    const tile = document.createElement("canvas");
    tile.width = 20;
    tile.height = 20;
    const tctx = tile.getContext("2d");
    tctx.fillStyle = "#ffe08a";
    tctx.fillRect(0, 0, 20, 20);
    tctx.fillStyle = "#e07a5f";
    tctx.beginPath();
    tctx.arc(10, 10, 6, 0, 2 * Math.PI);
    tctx.fill();
    ctx.fillStyle = ctx.createPattern(tile, "repeat");
    ctx.fillRect(520, 160, 100, 100);
    ctx.lineWidth = 1;
    ctx.strokeStyle = "black";
    ctx.strokeRect(520, 160, 100, 100);

    // Varjud: shadowOffsetX/Y, shadowBlur, shadowColor
    ctx.shadowOffsetX = 4;
    ctx.shadowOffsetY = 4;
    ctx.shadowBlur = 6;
    ctx.shadowColor = "rgba(0, 0, 0, 0.5)";
    ctx.fillStyle = "#2a9d8f";
    ctx.fillRect(20, 290, 100, 50);
    ctx.font = "bold 30px sans-serif";
    ctx.fillText("Vari", 150, 330);
    ctx.shadowColor = "transparent";
    ctx.shadowBlur = 0;
    ctx.shadowOffsetX = 0;
    ctx.shadowOffsetY = 0;
}

// Drawing text
const textCanvas = ref(null);

function drawText() {
    /** @type {CanvasRenderingContext2D} */
    const ctx = textCanvas.value.getContext("2d");

    // fillText ja strokeText
    ctx.font = "48px serif";
    ctx.fillStyle = "darkgreen";
    ctx.fillText("Tere, canvas!", 10, 55);
    ctx.strokeStyle = "darkred";
    ctx.strokeText("Tere, canvas!", 10, 115);

    // Fondid
    ctx.fillStyle = "black";
    ctx.font = "italic 24px 'Courier New', monospace";
    ctx.fillText("italic monospace 24px", 10, 160);
    ctx.font = "bold 24px sans-serif";
    ctx.fillText("bold sans-serif 24px", 10, 195);

    // textAlign: joondus vertikaaljoone x = 450 suhtes
    ctx.strokeStyle = "#999";
    ctx.beginPath();
    ctx.moveTo(450, 130);
    ctx.lineTo(450, 230);
    ctx.stroke();
    ctx.font = "20px sans-serif";
    ctx.fillStyle = "navy";
    const aligns = ["left", "center", "right"];
    aligns.forEach((align, i) => {
        ctx.textAlign = align;
        ctx.fillText("textAlign: " + align, 450, 155 + i * 30);
    });
    ctx.textAlign = "start";

    // textBaseline: horisontaaljoone y = 270 suhtes
    ctx.strokeStyle = "#999";
    ctx.beginPath();
    ctx.moveTo(0, 270);
    ctx.lineTo(640, 270);
    ctx.stroke();
    ctx.font = "16px sans-serif";
    ctx.fillStyle = "purple";
    const baselines = ["top", "hanging", "middle", "alphabetic", "bottom"];
    baselines.forEach((baseline, i) => {
        ctx.textBaseline = baseline;
        ctx.fillText("Ap " + baseline, 10 + i * 125, 270);
    });
    ctx.textBaseline = "alphabetic";

    // measureText: tekstile raam ümber
    ctx.font = "28px sans-serif";
    ctx.fillStyle = "black";
    const text = "measureText";
    const width = ctx.measureText(text).width;
    ctx.fillText(text, 10, 330);
    ctx.strokeStyle = "tomato";
    ctx.strokeRect(8, 306, width + 4, 32);
}

// Using images
const imagesCanvas = ref(null);

function drawImages() {
    /** @type {CanvasRenderingContext2D} */
    const ctx = imagesCanvas.value.getContext("2d");

    const img = new Image();
    img.onload = () => {
        // drawImage(image, x, y): originaalsuuruses
        ctx.drawImage(img, 0, 0);

        // drawImage(image, x, y, laius, kõrgus): skaleerimine
        ctx.drawImage(img, 410, 0, 200, 150);
        ctx.drawImage(img, 410, 160, 100, 75);

        // drawImage(image, sx, sy, sLaius, sKõrgus, dx, dy, dLaius, dKõrgus): lõikamine
        // lõikame välja maja ja suurendame selle
        ctx.drawImage(img, 270, 160, 100, 100, 520, 160, 200, 200);

        // kordamine: pilt väikeste plaatidena
        for (let i = 0; i < 4; i++) {
            for (let j = 0; j < 3; j++) {
                ctx.drawImage(img, 0, 310 + j * 50, 80, 60, i * 90 + 20, 310 + j * 50, 80, 45);
            }
        }

        ctx.strokeStyle = "black";
        ctx.lineWidth = 2;
        ctx.strokeRect(520, 160, 200, 200);
    };
    img.src = "/landscape.png";
}

// Transformations
const transformCanvas = ref(null);

function drawTransformations() {
    /** @type {CanvasRenderingContext2D} */
    const ctx = transformCanvas.value.getContext("2d");

    // save / restore: olek pannakse virna ja taastatakse hiljem
    ctx.fillStyle = "#cc3333";
    ctx.fillRect(0, 0, 150, 150);
    ctx.save();
    ctx.fillStyle = "#3377cc";
    ctx.fillRect(15, 15, 120, 120);
    ctx.save();
    ctx.fillStyle = "#ffffff";
    ctx.globalAlpha = 0.5;
    ctx.fillRect(30, 30, 90, 90);
    ctx.restore();
    ctx.fillRect(45, 45, 60, 60);
    ctx.restore();
    ctx.fillRect(60, 60, 30, 30);

    // translate: nihutab nullpunkti, siin ruudustik ringidest
    ctx.save();
    ctx.translate(180, 0);
    for (let i = 0; i < 3; i++) {
        for (let j = 0; j < 3; j++) {
            ctx.save();
            ctx.fillStyle = `rgb(${51 * i}, ${255 - 51 * i}, 255)`;
            ctx.translate(10 + j * 50, 10 + i * 50);
            ctx.fillRect(0, 0, 25, 25);
            ctx.restore();
        }
    }
    ctx.restore();

    // rotate: pöörab ümber nullpunkti, pöörame ruudu ümber selle keskpunkti
    ctx.save();
    ctx.translate(430, 75);
    for (let i = 0; i < 6; i++) {
        ctx.rotate((Math.PI / 180) * 15);
        ctx.fillStyle = `hsla(${i * 40}, 80%, 55%, 0.6)`;
        ctx.fillRect(-40, -40, 80, 80);
    }
    ctx.restore();

    // rotate + translate: õie kroonlehed
    ctx.save();
    ctx.translate(580, 75);
    ctx.fillStyle = "hotpink";
    for (let i = 0; i < 8; i++) {
        ctx.rotate((2 * Math.PI) / 8);
        ctx.beginPath();
        ctx.ellipse(0, 35, 12, 30, 0, 0, 2 * Math.PI);
        ctx.fill();
    }
    ctx.fillStyle = "gold";
    ctx.beginPath();
    ctx.arc(0, 0, 15, 0, 2 * Math.PI);
    ctx.fill();
    ctx.restore();

    // scale: skaleerib x- ja y-telge, negatiivne väärtus peegeldab
    ctx.fillStyle = "black";
    ctx.font = "32px sans-serif";
    ctx.save();
    ctx.translate(20, 220);
    ctx.fillText("Scale", 0, 0);
    ctx.scale(1.5, 0.5);
    ctx.fillText("Scale", 0, 20);
    ctx.restore();

    ctx.save();
    ctx.translate(300, 220);
    ctx.fillText("Peegel", 0, 0);
    ctx.scale(1, -1);
    ctx.globalAlpha = 0.4;
    ctx.fillText("Peegel", 0, 0);
    ctx.restore();

    // transform: kallutamine (skew) maatriksiga [a, b, c, d, e, f]
    ctx.save();
    ctx.fillStyle = "seagreen";
    ctx.transform(1, 0, -0.5, 1, 0, 0);
    ctx.fillRect(560, 190, 70, 60);
    ctx.restore();

    // setTransform tühistab eelnevad teisendused
    ctx.setTransform(1, 0, 0, 1, 0, 0);
}

// Compositing and clipping
const compositeCanvas = ref(null);

function drawCompositing() {
    /** @type {CanvasRenderingContext2D} */
    const ctx = compositeCanvas.value.getContext("2d");
    ctx.font = "12px sans-serif";

    // globalCompositeOperation: uus kujund (ring) joonistatakse vana (ruut) peale
    const operations = ["source-over", "source-in", "source-out", "source-atop",
        "destination-over", "destination-in", "destination-out", "destination-atop",
        "lighter", "xor", "multiply", "screen"];
    const cellW = 110;
    const cellH = 120;
    operations.forEach((op, i) => {
        const x = (i % 6) * cellW;
        const y = Math.floor(i / 6) * cellH;
        ctx.save();
        ctx.translate(x, y);
        // iga tehe tehakse eraldi ajutisel lõuendil, et tulemused ei seguneks
        const tmp = document.createElement("canvas");
        tmp.width = 100;
        tmp.height = 100;
        const t = tmp.getContext("2d");
        t.fillStyle = "#3b82f6";
        t.fillRect(10, 10, 50, 50);
        t.globalCompositeOperation = op;
        t.fillStyle = "#ef4444";
        t.beginPath();
        t.arc(60, 60, 30, 0, 2 * Math.PI);
        t.fill();
        ctx.drawImage(tmp, 0, 0);
        ctx.fillStyle = "black";
        ctx.fillText(op, 5, 112);
        ctx.restore();
    });

    // clip: kõik edasine joonistatakse ainult lõikeala sisse
    ctx.save();
    ctx.translate(0, 250);
    ctx.fillStyle = "#0b1d3a";
    ctx.fillRect(0, 0, 300, 150);

    // ringikujuline lõikeala
    ctx.beginPath();
    ctx.arc(75, 75, 60, 0, 2 * Math.PI);
    ctx.clip();

    // taevas gradient ja täpid ainult ringi sees
    const sky = ctx.createLinearGradient(0, 0, 0, 150);
    sky.addColorStop(0, "#1e3a8a");
    sky.addColorStop(1, "#f97316");
    ctx.fillStyle = sky;
    ctx.fillRect(0, 0, 150, 150);
    ctx.fillStyle = "white";
    for (let i = 0; i < 40; i++) {
        ctx.beginPath();
        ctx.arc(Math.random() * 150, Math.random() * 90, Math.random() * 1.5 + 0.3, 0, 2 * Math.PI);
        ctx.fill();
    }
    ctx.fillStyle = "#111827";
    ctx.fillRect(0, 115, 150, 35);
    ctx.restore();

    // clip tähekujuga (clip ei toimi enam pärast restore'i)
    ctx.save();
    ctx.translate(180, 250);
    ctx.beginPath();
    for (let i = 0; i < 5; i++) {
        const outer = (Math.PI * 2 * i) / 5 - Math.PI / 2;
        const inner = outer + Math.PI / 5;
        ctx.lineTo(60 + Math.cos(outer) * 60, 75 + Math.sin(outer) * 60);
        ctx.lineTo(60 + Math.cos(inner) * 25, 75 + Math.sin(inner) * 25);
    }
    ctx.closePath();
    ctx.clip();
    for (let i = 0; i < 10; i++) {
        ctx.fillStyle = i % 2 ? "gold" : "orangered";
        ctx.fillRect(0, i * 15, 120, 15);
    }
    ctx.restore();
}

// Basic animations
const solarCanvas = ref(null);
const clockCanvas = ref(null);
// requestAnimationFrame id-d, et animatsiooni saaks onUnmounted-is peatada
let solarId = null;
let clockId = null;

function drawSolarSystem() {
    /** @type {CanvasRenderingContext2D} */
    const ctx = solarCanvas.value.getContext("2d");
    const size = 300;

    function frame() {
        ctx.clearRect(0, 0, size, size);
        ctx.fillStyle = "#0b1020";
        ctx.fillRect(0, 0, size, size);

        // Päike
        ctx.save();
        ctx.translate(150, 150);
        ctx.fillStyle = "orange";
        ctx.beginPath();
        ctx.arc(0, 0, 22, 0, 2 * Math.PI);
        ctx.fill();

        // Maa orbiit
        ctx.strokeStyle = "rgba(255, 255, 255, 0.3)";
        ctx.beginPath();
        ctx.arc(0, 0, 105, 0, 2 * Math.PI);
        ctx.stroke();

        const time = new Date();
        // Maa teeb ringi 60 sekundiga, Kuu 10 sekundiga
        ctx.rotate(
            ((2 * Math.PI) / 60) * time.getSeconds() +
            ((2 * Math.PI) / 60000) * time.getMilliseconds(),
        );
        ctx.translate(105, 0);
        ctx.fillStyle = "dodgerblue";
        ctx.beginPath();
        ctx.arc(0, 0, 10, 0, 2 * Math.PI);
        ctx.fill();

        // Kuu pöörleb Maa ümber
        ctx.save();
        ctx.rotate(
            ((2 * Math.PI) / 6) * time.getSeconds() +
            ((2 * Math.PI) / 6000) * time.getMilliseconds(),
        );
        ctx.translate(0, 28);
        ctx.fillStyle = "lightgray";
        ctx.beginPath();
        ctx.arc(0, 0, 4, 0, 2 * Math.PI);
        ctx.fill();
        ctx.restore();
        ctx.restore();

        solarId = requestAnimationFrame(frame);
    }
    solarId = requestAnimationFrame(frame);
}

function drawClock() {
    /** @type {CanvasRenderingContext2D} */
    const ctx = clockCanvas.value.getContext("2d");

    function frame() {
        const now = new Date();
        ctx.save();
        ctx.clearRect(0, 0, 300, 300);
        ctx.translate(150, 150);
        ctx.scale(0.9, 0.9);
        ctx.rotate(-Math.PI / 2);
        ctx.strokeStyle = "black";
        ctx.fillStyle = "white";
        ctx.lineCap = "round";

        // tunnimärgid
        ctx.save();
        for (let i = 0; i < 12; i++) {
            ctx.beginPath();
            ctx.rotate(Math.PI / 6);
            ctx.moveTo(100, 0);
            ctx.lineTo(120, 0);
            ctx.lineWidth = 8;
            ctx.stroke();
        }
        ctx.restore();

        // minutimärgid
        ctx.save();
        ctx.lineWidth = 3;
        for (let i = 0; i < 60; i++) {
            if (i % 5 !== 0) {
                ctx.beginPath();
                ctx.moveTo(117, 0);
                ctx.lineTo(120, 0);
                ctx.stroke();
            }
            ctx.rotate(Math.PI / 30);
        }
        ctx.restore();

        const sec = now.getSeconds() + now.getMilliseconds() / 1000;
        const min = now.getMinutes() + sec / 60;
        const hr = (now.getHours() % 12) + min / 60;

        // tunniosuti
        ctx.save();
        ctx.rotate((Math.PI / 6) * hr);
        ctx.lineWidth = 14;
        ctx.beginPath();
        ctx.moveTo(-20, 0);
        ctx.lineTo(70, 0);
        ctx.stroke();
        ctx.restore();

        // minutiosuti
        ctx.save();
        ctx.rotate((Math.PI / 30) * min);
        ctx.lineWidth = 10;
        ctx.beginPath();
        ctx.moveTo(-28, 0);
        ctx.lineTo(100, 0);
        ctx.stroke();
        ctx.restore();

        // sekundiosuti
        ctx.save();
        ctx.rotate((Math.PI / 30) * sec);
        ctx.strokeStyle = "#d00";
        ctx.fillStyle = "#d00";
        ctx.lineWidth = 6;
        ctx.beginPath();
        ctx.moveTo(-30, 0);
        ctx.lineTo(83, 0);
        ctx.stroke();
        ctx.beginPath();
        ctx.arc(0, 0, 10, 0, 2 * Math.PI);
        ctx.fill();
        ctx.restore();

        ctx.restore();
        clockId = requestAnimationFrame(frame);
    }
    clockId = requestAnimationFrame(frame);
}

// Advanced animations
const ballCanvas = ref(null);
let ballId = null;

function drawBall() {
    const canvas = ballCanvas.value;
    /** @type {CanvasRenderingContext2D} */
    const ctx = canvas.getContext("2d");

    const ball = {
        x: 100,
        y: 100,
        vx: 5, // kiirus
        vy: 2,
        radius: 25,
        color: "tomato",
        draw() {
            ctx.beginPath();
            ctx.arc(this.x, this.y, this.radius, 0, Math.PI * 2, true);
            ctx.closePath();
            ctx.fillStyle = this.color;
            ctx.fill();
        },
    };

    let running = false;
    let raf = null;

    function frame() {
        // poolläbipaistev täitmine jätab palli järele jälje
        ctx.fillStyle = "rgba(255, 255, 255, 0.3)";
        ctx.fillRect(0, 0, canvas.width, canvas.height);

        ball.draw();
        ball.x += ball.vx;
        ball.y += ball.vy;

        // kiirendus: gravitatsioon muudab vy-d ja õhutakistus aeglustab
        ball.vy *= 0.99;
        ball.vy += 0.25;

        // põrked seintelt
        if (ball.y + ball.vy > canvas.height - ball.radius || ball.y + ball.vy < ball.radius) {
            ball.vy = -ball.vy;
        }
        if (ball.x + ball.vx > canvas.width - ball.radius || ball.x + ball.vx < ball.radius) {
            ball.vx = -ball.vx;
        }

        raf = requestAnimationFrame(frame);
        ballId = raf;
    }

    // hiirega juhtimine: pall järgib hiirt, klõps käivitab liikumise
    canvas.addEventListener("mousemove", (e) => {
        if (!running) {
            ctx.clearRect(0, 0, canvas.width, canvas.height);
            const rect = canvas.getBoundingClientRect();
            ball.x = e.clientX - rect.left;
            ball.y = e.clientY - rect.top;
            ball.draw();
        }
    });
    canvas.addEventListener("click", () => {
        if (!running) {
            raf = requestAnimationFrame(frame);
            ballId = raf;
            running = true;
        }
    });
    canvas.addEventListener("mouseout", () => {
        cancelAnimationFrame(raf);
        running = false;
    });

    ball.draw();
}

// Pixel manipulation
const pixelCanvas = ref(null);
const pickedColor = ref("liiguta hiirt pildi kohal");
const pickedRgba = ref("rgba(0, 0, 0, 0)");
let pixelImage = null;

function drawPixels() {
    const canvas = pixelCanvas.value;
    /** @type {CanvasRenderingContext2D} */
    const ctx = canvas.getContext("2d", { willReadFrequently: true });

    pixelImage = new Image();
    // pilt on samast projektist (public/), muidu getImageData CORS-i tõttu ei töötaks
    pixelImage.onload = () => {
        ctx.drawImage(pixelImage, 0, 0);
    };
    pixelImage.src = "/landscape.png";

    // värvivalija: loeme pikslit hiire all
    canvas.addEventListener("mousemove", (e) => {
        const rect = canvas.getBoundingClientRect();
        const x = Math.floor(e.clientX - rect.left);
        const y = Math.floor(e.clientY - rect.top);
        const [r, g, b, a] = ctx.getImageData(x, y, 1, 1).data;
        pickedRgba.value = `rgba(${r}, ${g}, ${b}, ${a / 255})`;
        pickedColor.value = `${pickedRgba.value} (x: ${x}, y: ${y})`;
    });
}

function applyFilter(type) {
    const canvas = pixelCanvas.value;
    const ctx = canvas.getContext("2d", { willReadFrequently: true });
    const imageData = ctx.getImageData(0, 0, canvas.width, canvas.height);
    const data = imageData.data;

    for (let i = 0; i < data.length; i += 4) {
        if (type === "invert") {
            data[i] = 255 - data[i];
            data[i + 1] = 255 - data[i + 1];
            data[i + 2] = 255 - data[i + 2];
        } else if (type === "grayscale") {
            const avg = (data[i] + data[i + 1] + data[i + 2]) / 3;
            data[i] = avg;
            data[i + 1] = avg;
            data[i + 2] = avg;
        } else if (type === "sepia") {
            const r = data[i];
            const g = data[i + 1];
            const b = data[i + 2];
            data[i] = Math.min(255, r * 0.393 + g * 0.769 + b * 0.189);
            data[i + 1] = Math.min(255, r * 0.349 + g * 0.686 + b * 0.168);
            data[i + 2] = Math.min(255, r * 0.272 + g * 0.534 + b * 0.131);
        }
    }
    ctx.putImageData(imageData, 0, 0);
}

function resetPixels() {
    const canvas = pixelCanvas.value;
    const ctx = canvas.getContext("2d", { willReadFrequently: true });
    ctx.clearRect(0, 0, canvas.width, canvas.height);
    ctx.drawImage(pixelImage, 0, 0);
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
    drawStyles();
    drawText();
    drawImages();
    drawTransformations();
    drawCompositing();
    drawSolarSystem();
    drawClock();
    drawBall();
    drawPixels();
});

onUnmounted(() => {
    // peatame animatsioonid, muidu jooksevad need edasi ka teisel lehel
    cancelAnimationFrame(solarId);
    cancelAnimationFrame(clockId);
    cancelAnimationFrame(ballId);
});

</script>
<template>
    <h2 class="title is-4">Basic usage</h2>
    <canvas id="canvas" width="1400" height="600"></canvas>

    <h2 class="title is-4">Drawing shapes</h2>
    <canvas ref="shapesCanvas" width="560" height="300"></canvas>

    <h2 class="title is-4">Applying styles and colors</h2>
    <canvas ref="stylesCanvas" width="640" height="360"></canvas>

    <h2 class="title is-4">Drawing text</h2>
    <canvas ref="textCanvas" width="640" height="360"></canvas>

    <h2 class="title is-4">Using images</h2>
    <canvas ref="imagesCanvas" width="740" height="480"></canvas>

    <h2 class="title is-4">Transformations</h2>
    <canvas ref="transformCanvas" width="660" height="280"></canvas>

    <h2 class="title is-4">Compositing and clipping</h2>
    <canvas ref="compositeCanvas" width="660" height="410"></canvas>

    <h2 class="title is-4">Basic animations</h2>
    <canvas ref="solarCanvas" width="300" height="300"></canvas>
    <canvas ref="clockCanvas" width="300" height="300"></canvas>

    <h2 class="title is-4">Advanced animations</h2>
    <p>Liiguta hiirt, et palli kaasa viia. Klõpsa, et pall hakkaks põrkama. Kui hiir lahkub, pall peatub.</p>
    <canvas ref="ballCanvas" width="600" height="300"></canvas>

    <h2 class="title is-4">Pixel manipulation</h2>
    <div class="buttons">
        <button class="button" @click="applyFilter('grayscale')">Halltoonid</button>
        <button class="button" @click="applyFilter('invert')">Inverteeri</button>
        <button class="button" @click="applyFilter('sepia')">Seepia</button>
        <button class="button is-light" @click="resetPixels">Lähtesta</button>
    </div>
    <canvas ref="pixelCanvas" width="400" height="300"></canvas>
    <p>
        Värvivalija: {{ pickedColor }}
        <span class="swatch" :style="{ background: pickedRgba }"></span>
    </p>
</template>
<style scoped>
    canvas {
        border: 1px black solid;
    }
    .swatch {
        display: inline-block;
        width: 1.5em;
        height: 1.5em;
        border: 1px solid black;
        vertical-align: middle;
    }
</style>
