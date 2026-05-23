# Proyecto_Fisica_Final

<!DOCTYPE html>
<html lang="es">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0, user-scalable=no">
    <title>Física Tracker Web</title>
    <style>
        :root {
            --bg: #0B0F19; --panel: #111827; --card: #1F2937;
            --blue: #38BDF8; --green: #10B981; --amber: #F59E0B;
            --red: #EF4444; --text: #F9FAFB; --hint: #9CA3AF;
        }
        body {
            margin: 0; padding: 0; background-color: var(--bg); color: var(--text);
            font-family: 'Segoe UI', Roboto, Helvetica, Arial, sans-serif;
            display: flex; flex-direction: column; align-items: center;
        }
        #header { width: 100%; background: var(--panel); padding: 15px 20px; box-sizing: border-box; display: flex; justify-content: space-between; align-items: center; }
        #header h1 { margin: 0; font-size: 1.2rem; color: var(--blue); }
        #status { font-size: 0.9rem; color: var(--hint); }
        
        #video-container { position: relative; margin: 15px; border-radius: 12px; overflow: hidden; border: 2px solid var(--card); background: #000; }
        canvas { display: block; max-width: 100%; height: auto; cursor: crosshair; }
        video { display: none; } /* Oculto, OpenCV lee de aquí para dibujar en el canvas */
        
        #metrics { display: flex; width: 100%; padding: 0 15px; box-sizing: border-box; gap: 10px; margin-bottom: 15px; }
        .card { flex: 1; background: var(--card); padding: 15px; border-radius: 12px; }
        .card-title { font-size: 0.7rem; font-weight: bold; color: var(--hint); margin-bottom: 5px; }
        .card-value { font-size: 1.4rem; font-weight: bold; font-family: monospace; }
        
        #controls { display: flex; gap: 10px; padding: 10px; width: 100%; justify-content: center; background: var(--panel); position: fixed; bottom: 0; }
        button { border: none; border-radius: 8px; padding: 12px 15px; font-size: 1rem; font-weight: bold; color: white; cursor: pointer; flex: 1; max-width: 120px; }
        .btn-green { background: var(--green); } .btn-gray { background: var(--card); color: var(--hint); } .btn-blue { background: var(--blue); }
        
        #overlay { position: absolute; top: 0; left: 0; width: 100%; height: 100%; background: rgba(0,0,0,0.6); display: none; pointer-events: none; }
        #overlay-text { position: absolute; top: 20px; left: 15px; color: var(--amber); font-weight: bold; }
    </style>
    <!-- Cargar OpenCV.js (Puede tardar unos segundos la primera vez) -->
    <script async src="https://docs.opencv.org/4.8.0/opencv.js" onload="onOpenCvReady();" type="text/javascript"></script>
</head>
<body>


    <div id="header">
        <h1>● Física Tracker</h1>
        <div id="status">Cargando motor IA...</div>
    </div>


    <div id="video-container">
        <video id="videoInput" width="640" height="480" autoplay playsinline></video>
        <canvas id="canvasOutput" width="640" height="480"></canvas>
        <div id="overlay"><div id="overlay-text">MODO CALIBRACIÓN: Toca 2 puntos</div></div>
    </div>


    <div id="metrics">
        <div class="card">
            <div class="card-title">VELOCIDAD</div>
            <div class="card-value" style="color: var(--blue);" id="lbl-vel">0.00 m/s</div>
        </div>
        <div class="card">
            <div class="card-title">ACELERACIÓN</div>
            <div class="card-value" style="color: var(--amber);" id="lbl-acc">0.00 m/s²</div>
        </div>
    </div>
    <div style="width: 100%; padding: 0 15px; box-sizing: border-box; margin-bottom: 80px;">
        <div class="card" style="display: flex; justify-content: space-between;">
            <div>
                <div class="card-title">MOVIMIENTO</div>
                <div class="card-value" style="color: var(--green);" id="lbl-mov">—</div>
            </div>
            <div style="text-align: right;">
                <div class="card-title">CALIBRACIÓN</div>
                <div class="card-value" style="color: var(--hint); font-size:1rem;" id="lbl-factor">0.005 m/px</div>
            </div>
        </div>
    </div>


    <div id="controls">
        <button class="btn-green" id="btn-start" disabled>▶ Iniciar</button>
        <button class="btn-gray" id="btn-pause" disabled>⏸ Pausar</button>
        <button class="btn-blue" id="btn-cal" disabled>📏 Calibrar</button>
    </div>


<script>
// ==========================================
// MÓDULO FÍSICO (Traducido de Python a JS)
// ==========================================
class ModuloFisica {
    constructor(buffer_size = 10) {
        this.buffer_size = buffer_size;
        this.reset();
    }
    reset() {
        this.tiempos = []; this.vel_x = []; this.vel_y = []; this.vel_mag = [];
        this.acc_x = []; this.acc_y = []; this.acc_mag = [];
        this.last_x = null; this.last_y = null;
    }
    actualizar(t, x, y) {
        this.tiempos.push(t);
        if (this.last_x !== null) {
            let dt = t - this.tiempos[this.tiempos.length - 2];
            if (dt > 0) {
                let vx = (x - this.last_x) / dt;
                let vy = (y - this.last_y) / dt;
                this.vel_x.push(vx); this.vel_y.push(vy);
                this.vel_mag.push(Math.sqrt(vx*vx + vy*vy));
                if (this.vel_x.length > this.buffer_size) { this.vel_x.shift(); this.vel_y.shift(); this.vel_mag.shift(); }


                if (this.vel_x.length > 1) {
                    let ax = (this.vel_x[this.vel_x.length-1] - this.vel_x[this.vel_x.length-2]) / dt;
                    let ay = (this.vel_y[this.vel_y.length-1] - this.vel_y[this.vel_y.length-2]) / dt;
                    this.acc_x.push(ax); this.acc_y.push(ay);
                    this.acc_mag.push(Math.sqrt(ax*ax + ay*ay));
                    if (this.acc_x.length > this.buffer_size) { this.acc_x.shift(); this.acc_y.shift(); this.acc_mag.shift(); }
                }
            }
        }
        this.last_x = x; this.last_y = y;
        if (this.tiempos.length > this.buffer_size + 1) this.tiempos.shift();
    }
    
    getMean(arr) { return arr.reduce((a, b) => a + b, 0) / arr.length; }
    getVar(arr, mean) { return arr.reduce((a, b) => a + Math.pow(b - mean, 2), 0) / arr.length; }


    clasificar_movimiento() {
        if (this.acc_mag.length < 5) return "Analizando...";
        let v_slice = this.vel_mag.slice(-5);
        let a_slice = this.acc_mag.slice(-5);
        let ay_slice = this.acc_y.slice(-5);


        let mean_v = this.getMean(v_slice);
        let mean_a = this.getMean(a_slice);
        let var_v = this.getVar(v_slice, mean_v);
        let var_a = this.getVar(a_slice, mean_a);
        let mean_ay = this.getMean(ay_slice);


        if (Math.abs(mean_ay - 9.81) <= 9.81 * 0.15 && mean_a > 5.0) return "Caída Libre";
        if (var_v < 0.5 && mean_a < 1.0) return "MRU";
        if (mean_a >= 1.0 && var_a < 2.0) return "MRUV";
        return "Mov. Irregular";
    }
    obtener_metricas() {
        let v = this.vel_mag.length > 0 ? this.vel_mag[this.vel_mag.length-1] : 0;
        let a = this.acc_mag.length > 0 ? this.acc_mag[this.acc_mag.length-1] : 0;
        return [v, a];
    }
}


// ==========================================
// CONTROL DE ESTADO E INTERFAZ
// ==========================================
let video = document.getElementById('videoInput');
let canvas = document.getElementById('canvasOutput');
let ctx = canvas.getContext('2d');


let isPlaying = false;
let isCalibrating = false;
let puntosCalibracion = [];
let factor = 0.005;
let smooth_x = null, smooth_y = null;
let t_inicio = 0;
let streaming = false;


let fisica = new ModuloFisica();


// Variables OpenCV que inicializaremos cuando cargue
let src, blurred, fgmask, M, fgbg, contours, hierarchy;


function onOpenCvReady() {
    document.getElementById('status').innerText = "Solicitando cámara...";
    
    // Pedir cámara trasera (ideal para celulares)
    navigator.mediaDevices.getUserMedia({ video: { facingMode: "environment", width: 640, height: 480 }, audio: false })
    .then(function(stream) {
        video.srcObject = stream;
        video.play();
        document.getElementById('status').innerText = "⏸ Listo";
        
        // Habilitar botones
        document.getElementById('btn-start').disabled = false;
        document.getElementById('btn-pause').disabled = false;
        document.getElementById('btn-cal').disabled = false;
        
        video.addEventListener("canplay", function() {
            if (!streaming) {
                // Configurar matrices de OpenCV
                src = new cv.Mat(video.videoHeight, video.videoWidth, cv.CV_8UC4);
                blurred = new cv.Mat(video.videoHeight, video.videoWidth, cv.CV_8UC4);
                fgmask = new cv.Mat(video.videoHeight, video.videoWidth, cv.CV_8UC1);
                M = cv.Mat.ones(5, 5, cv.CV_8U);
                fgbg = new cv.BackgroundSubtractorMOG2(500, 50, true);
                contours = new cv.MatVector();
                hierarchy = new cv.Mat();
                streaming = true;
                requestAnimationFrame(processVideo); // Iniciar bucle
            }
        });
    })
    .catch(function(err) {
        document.getElementById('status').innerText = "Error: " + err;
        document.getElementById('status').style.color = "var(--red)";
    });
}


// ==========================================
// BUCLE PRINCIPAL DE PROCESAMIENTO
// ==========================================
function processVideo() {
    if (!streaming) return;


    // Siempre dibujamos el video base
    ctx.drawImage(video, 0, 0, canvas.width, canvas.height);


    if (isPlaying) {
        try {
            // Leer imagen del canvas oculto
            src.data.set(ctx.getImageData(0, 0, canvas.width, canvas.height).data);
            
            // 1. Suavizar
            cv.GaussianBlur(src, blurred, new cv.Size(7, 7), 0, 0, cv.BORDER_DEFAULT);
            // 2. Extraer fondo
            fgbg.apply(blurred, fgmask);
            // 3. Limpiar ruido
            cv.threshold(fgmask, fgmask, 200, 255, cv.THRESH_BINARY);
            cv.erode(fgmask, fgmask, M, new cv.Point(-1, -1), 2);
            cv.dilate(fgmask, fgmask, M, new cv.Point(-1, -1), 3);
            
            // 4. Encontrar contornos
            cv.findContours(fgmask, contours, hierarchy, cv.RETR_EXTERNAL, cv.CHAIN_APPROX_SIMPLE);


            let maxArea = 0;
            let bestRect = null;
            
            for (let i = 0; i < contours.size(); ++i) {
                let cnt = contours.get(i);
                let area = cv.contourArea(cnt);
                if (area > 1500 && area > maxArea) {
                    maxArea = area;
                    bestRect = cv.boundingRect(cnt);
                }
            }


            if (bestRect) {
                let cx = bestRect.x + bestRect.width / 2;
                let cy = bestRect.y + bestRect.height / 2;


                if (smooth_x === null) {
                    smooth_x = cx; smooth_y = cy;
                } else {
                    smooth_x = 0.25 * cx + 0.75 * smooth_x;
                    smooth_y = 0.25 * cy + 0.75 * smooth_y;
                }


                // Dibujar en el canvas
                ctx.strokeStyle = "#10B981"; ctx.lineWidth = 2;
                ctx.strokeRect(bestRect.x, bestRect.y, bestRect.width, bestRect.height);
                
                ctx.beginPath();
                ctx.arc(smooth_x, smooth_y, 8, 0, 2 * Math.PI);
                ctx.fillStyle = "#38BDF8"; ctx.fill();


                // Lógica Física
                if (!isCalibrating) {
                    let t_actual = (Date.now() - t_inicio) / 1000.0;
                    fisica.actualizar(t_actual, smooth_x * factor, smooth_y * factor);
                    
                    let [vel, acc] = fisica.obtener_metricas();
                    document.getElementById('lbl-vel').innerText = vel.toFixed(2) + " m/s";
                    document.getElementById('lbl-acc').innerText = acc.toFixed(2) + " m/s²";
                    document.getElementById('lbl-mov').innerText = fisica.clasificar_movimiento();
                }
            }
        } catch (err) {
            console.error(err);
        }
    }


    // Dibujar modo calibración por encima
    if (isCalibrating) {
        ctx.fillStyle = "rgba(0,0,0,0.4)";
        ctx.fillRect(0, 0, canvas.width, canvas.height);
        
        ctx.fillStyle = "#EF4444";
        puntosCalibracion.forEach((p, i) => {
            ctx.beginPath(); ctx.arc(p.x, p.y, 6, 0, 2*Math.PI); ctx.fill();
            ctx.font = "16px Arial"; ctx.fillText("P"+(i+1), p.x + 10, p.y - 10);
        });
        
        if (puntosCalibracion.length == 1) {
            ctx.beginPath();
            ctx.moveTo(puntosCalibracion[0].x, puntosCalibracion[0].y);
            ctx.lineTo(mouseX, mouseY);
            ctx.strokeStyle = "#F59E0B"; ctx.lineWidth = 2; ctx.stroke();
        }
    }


    requestAnimationFrame(processVideo);
}


// ==========================================
// EVENTOS DE INTERFAZ Y MOUSE/TOUCH
// ==========================================
document.getElementById('btn-start').onclick = () => {
    isPlaying = true;
    t_inicio = Date.now();
    document.getElementById('status').innerText = "● Grabando";
    document.getElementById('status').style.color = "var(--green)";
};


document.getElementById('btn-pause').onclick = () => {
    isPlaying = false;
    isCalibrating = false;
    document.getElementById('overlay').style.display = 'none';
    document.getElementById('status').innerText = "⏸ Pausado";
    document.getElementById('status').style.color = "var(--hint)";
};


document.getElementById('btn-cal').onclick = () => {
    isCalibrating = !isCalibrating;
    puntosCalibracion = [];
    document.getElementById('overlay').style.display = isCalibrating ? 'block' : 'none';
};


let mouseX = 0, mouseY = 0;
canvas.addEventListener('mousemove', (e) => {
    let rect = canvas.getBoundingClientRect();
    mouseX = (e.clientX - rect.left) * (canvas.width / rect.width);
    mouseY = (e.clientY - rect.top) * (canvas.height / rect.height);
});


canvas.addEventListener('click', (e) => {
    if (!isCalibrating) return;
    let rect = canvas.getBoundingClientRect();
    let x = (e.clientX - rect.left) * (canvas.width / rect.width);
    let y = (e.clientY - rect.top) * (canvas.height / rect.height);
    
    puntosCalibracion.push({x, y});
    
    if (puntosCalibracion.length === 2) {
        let p1 = puntosCalibracion[0], p2 = puntosCalibracion[1];
        let distPx = Math.sqrt(Math.pow(p1.x - p2.x, 2) + Math.pow(p1.y - p2.y, 2));
        
        // Timeout para permitir que el canvas dibuje el segundo punto antes del alert
        setTimeout(() => {
            let distM = prompt(`Distancia medida: ${distPx.toFixed(1)} px.\nIntroduce la distancia real en metros (ej. 0.3):`);
            if (distM && !isNaN(distM)) {
                factor = parseFloat(distM) / distPx;
                document.getElementById('lbl-factor').innerText = factor.toFixed(5) + " m/px";
                fisica.reset();
                smooth_x = null; smooth_y = null;
            }
            isCalibrating = false;
            puntosCalibracion = [];
            document.getElementById('overlay').style.display = 'none';
        }, 50);
    }
});
</script>
</body>
</html>
