# Practica-Individual-Matematica-5-Niveles
<!DOCTYPE html>
<html lang="es">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>MathMaster Pro - Jerarquía de Operaciones</title>
    <style>
        :root {
            --primary: #6366f1;
            --success: #22c55e;
            --error: #ef4444;
            --dark: #1e293b;
            --bg: #f1f5f9;
        }
        body { font-family: 'Segoe UI', sans-serif; background: var(--bg); display: flex; justify-content: center; align-items: center; min-height: 100vh; margin: 0; }
        .card { background: white; padding: 2rem; border-radius: 1.5rem; box-shadow: 0 20px 25px -5px rgba(0,0,0,0.1); width: 95%; max-width: 600px; text-align: center; }
        .stats { display: flex; justify-content: space-between; margin-bottom: 1.5rem; font-weight: 800; color: #64748b; font-size: 0.9rem; text-transform: uppercase; }
        .lvl-tag { background: var(--primary); color: white; padding: 5px 15px; border-radius: 20px; margin-bottom: 10px; display: inline-block; }
        .expression-box { font-size: 2.2rem; padding: 2rem; background: #f8fafc; border: 2px solid #e2e8f0; border-radius: 1rem; margin: 1.5rem 0; color: var(--dark); font-weight: bold; min-height: 80px; display: flex; justify-content: center; align-items: center; }
        .input-area { display: flex; gap: 10px; justify-content: center; }
        input { font-size: 1.5rem; width: 140px; padding: 0.8rem; text-align: center; border: 3px solid #cbd5e1; border-radius: 0.8rem; transition: 0.3s; }
        input:focus { border-color: var(--primary); outline: none; box-shadow: 0 0 10px rgba(99, 102, 241, 0.2); }
        button { background: var(--primary); color: white; border: none; padding: 0.8rem 2rem; font-size: 1.1rem; font-weight: bold; border-radius: 0.8rem; cursor: pointer; transition: 0.2s; }
        button:hover { filter: brightness(1.1); transform: translateY(-2px); }
        .feedback { margin-top: 1.5rem; font-size: 1.1rem; font-weight: 600; min-height: 1.6rem; }
        .correct { color: var(--success); }
        .incorrect { color: var(--error); }
        .progress-bar { height: 8px; width: 100%; background: #e2e8f0; border-radius: 4px; margin-top: 20px; overflow: hidden; }
        .progress-fill { height: 100%; background: var(--success); width: 0%; transition: 0.5s; }
    </style>
</head>
<body>

<div class="card">
    <div class="stats">
        <span>Aciertos: <span id="hits">0</span>/5</span>
        <span>Intentos: <span id="tries">0</span></span>
    </div>
    <div class="lvl-tag" id="lvl-name">Nivel 1</div>
    
    <div class="expression-box" id="problem">Cargando...</div>
    
    <div class="input-area">
        <input type="number" id="answer" placeholder="?">
        <button onclick="check()">Verificar</button>
    </div>
    
    <div id="feedback" class="feedback"></div>
    <div class="progress-bar"><div class="progress-fill" id="progress"></div></div>
</div>

<script>
    // BANCO DE DATOS EXTENSO
    const bancoEjercicios = {
        1: [ // Paréntesis simples + y -
            {e: "12 + (8 - 5)", a: 15}, {e: "20 - (10 + 4)", a: 6}, {e: "(15 - 7) + 12", a: 20},
            {e: "30 - (15 - 5)", a: 20}, {e: "(9 + 11) - 5", a: 15}, {e: "18 + (4 - 9)", a: 13},
            {e: "25 - (10 + 10)", a: 5}, {e: "(5 + 5) - (2 + 2)", a: 6}, {e: "40 - (20 - 5)", a: 25}
        ],
        2: [ // Paréntesis + Corchetes, mezcla básica
            {e: "5 + [2 * (3 + 1)]", a: 13}, {e: "20 / [2 * (7 - 2)]", a: 2}, {e: "[10 + (4 * 2)] - 5", a: 13},
            {e: "2 * [(12 - 4) / 2]", a: 8}, {e: "15 - [3 + (10 - 5)]", a: 7}, {e: "[8 + (12 / 3)] * 2", a: 24},
            {e: "30 / [15 - (5 * 2)]", a: 6}, {e: "[(9 - 3) * 2] + 8", a: 20}, {e: "10 + [5 * (8 - 6)]", a: 20}
        ],
        3: [ // Regla de signos (Multiplicación y división)
            {e: "(-12) / 3", a: -4}, {e: "(-5) * (-4)", a: 20}, {e: "20 / (-5)", a: -4},
            {e: "(-8) * 2 + 10", a: -6}, {e: "15 / (-3) - 2", a: -7}, {e: "(-10) / (-2) * 3", a: 15},
            {e: "6 * (-3) + 20", a: 2}, {e: "(-25) / 5 + 5", a: 0}, {e: "(-2) * (-2) * (-2)", a: -8}
        ],
        4: [ // Jerarquía completa { [ ( ) ] }
            {e: "15 - [12 - (6 - 11)]", a: -2}, {e: "{2 * [5 + (10 / 2)]}", a: 20}, {e: "20 + {3 * [10 - (2 * 4)]}", a: 26},
            {e: "{[12 / 3] + 6} * 2", a: 20}, {e: "100 / {5 * [12 - (4 * 2)]}", a: 5}, {e: "{-5 + [10 / (2 + 3)]}", a: -3},
            {e: "[(18 / 6) + 7] * (-2)", a: -20}, {e: "{15 - [2 * (3 + 2)]}", a: 5}
        ],
        5: [ // Mixtas difíciles (Súper nivel)
            {e: "(-12) / 3 - [13 - (-4)]", a: -21}, {e: "(4 - 8 + 6) / 2 * 14", a: 14}, {e: "(-5 + 10) * [12 / (-3)]", a: -20},
            {e: "{[(-2) * 3] + 10} / (-2)", a: -2}, {e: "25 - [(-10) / 2 + (8 * 2)]", a: 14}, {e: "[(15 / -3) + 10] * (2 - 5)", a: -15}
        ]
    };

    let nivelActual = 1;
    let aciertos = 0;
    let intentos = 0;
    let ejercicioActivo = null;
    let listaMezclada = [];

    function mezclar(array) {
        return array.sort(() => Math.random() - 0.5);
    }

    function cargarNivel() {
        listaMezclada = mezclar([...bancoEjercicios[nivelActual]]);
        aciertos = 0;
        document.getElementById('lvl-name').innerText = `Nivel ${nivelActual}`;
        actualizarUI();
        nuevoEjercicio();
    }

    function nuevoEjercicio() {
        if (listaMezclada.length === 0) {
            // Si se acaban los ejercicios del banco, volvemos a mezclar para que no se detenga
            listaMezclada = mezclar([...bancoEjercicios[nivelActual]]);
        }
        ejercicioActivo = listaMezclada.pop();
        document.getElementById('problem').innerText = ejercicioActivo.e;
        document.getElementById('answer').value = '';
        document.getElementById('answer').focus();
    }

    function actualizarUI() {
        document.getElementById('hits').innerText = aciertos;
        document.getElementById('tries').innerText = intentos;
        document.getElementById('progress').style.width = (aciertos * 20) + "%";
    }

    function check() {
        const resUsuario = parseInt(document.getElementById('answer').value);
        const feedback = document.getElementById('feedback');
        intentos++;

        if (resUsuario === ejercicioActivo.a) {
            aciertos++;
            feedback.innerHTML = '<span class="correct">¡Correcto! +1 acierto ✨</span>';
            if (aciertos >= 5) {
                subirNivel();
            } else {
                actualizarUI();
                setTimeout(nuevoEjercicio, 1200);
            }
        } else {
            feedback.innerHTML = '<span class="incorrect">Incorrecto, intenta el siguiente... ❌</span>';
            setTimeout(nuevoEjercicio, 1500);
        }
        actualizarUI();
    }

    function subirNivel() {
        if (nivelActual < 5) {
            nivelActual++;
            document.getElementById('feedback').innerHTML = '<span class="correct">¡NIVEL SUPERADO! Prepárate... 🚀</span>';
            setTimeout(cargarNivel, 2000);
        } else {
            document.querySelector('.card').innerHTML = "<h1>🏆 ¡MAESTRO DE LAS MATEMÁTICAS!</h1><p>Has completado todos los niveles con éxito.</p><button onclick='location.reload()'>Jugar de nuevo</button>";
        }
    }

    // Iniciar el juego
    cargarNivel();

    // Detectar tecla Enter
    document.getElementById('answer').addEventListener('keypress', (e) => {
        if (e.key === 'Enter') check();
    });
</script>

</body>
</html>
