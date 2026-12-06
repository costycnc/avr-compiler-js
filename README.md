Compiler Uploader Online https://costycnc.github.io/avr-compiler-js/

source :

https://github.com/dbuezas/arduino-web-uploader

https://github.com/LingDong-/avrlass



# 🪓 The "Wooden Toy" Philosophy behind avr-compiler-js

Most modern IDEs and frameworks treat beginners like spoiled children. They hand them a high-tech, sealed electronic robot (like massive `.NET` frameworks or thick abstraction layers). The beginner presses a big green button, a LED blinks, and they feel like a giant. 

But this is a psychological trap. Because the robot is a black box, the beginner can never open it, modify it, or adapt it. They become passive passengers, entirely dependent on pre-fabricated tools built by billion-dollar corporations.

**This project is a rebellion against that dependency. It is an invitation to play with a wooden toy.**

### 🧸 The Teddy Bear vs. The Mountain of Plastic
Ask yourself: What happens when you give a child a simple, raw teddy bear or a handmade wooden car? They fall in love with it. They understand it. It triggers their imagination, creating a lifelong, deep connection. But if you fill their room with complex, closed electronic toys, you will soon find a mountain of abandoned plastic in the corner. Children—and programmers—get bored of things they are not allowed to understand or modify.

University websites often tell you that Assembly is "the hardest language" because they measure difficulty by the amount of text needed to build massive software. **But they are completely wrong.**

Is walking hard? No. It only becomes hard if you force a beginner to run 100 miles on their very first day. 

### ⚙️ Shaping Gears with Your Mind
Understanding a CPU register is not rocket science; it is pure, beautiful logic. 

In mechanical engineering, if a steel gear is cast poorly, you are stuck. You cannot easily reshape it on the fly. **In Assembly, you can.** You build the gear tooth by tooth, using nothing but your own logic directly on the silicon. If your stepper motors or CNC axes need microsecond-perfect timing, you don't pray for an OS thread to look after you. You reshape the timer register yourself. You own the machine.

The purest joy for a beginner is turning on a physical LED by writing directly into a CPU register, or sending a character over a serial interface without any hidden software layers. In that exact microsecond, the mind shifts. From that moment on, they will look at heavy, 500-megabyte modern software with different eyes, instantly seeing the waste of resources underneath.

`avr-compiler-js` was built client-side in pure JavaScript to strip away the bureaucracy of software installation. No heavy setups, no `.NET` bloat, no installer permissions. Just you, your browser, and the raw, naked ATmega328 processor in your hands.

Let's bring beginners back to the beauty of the foundations. Let's build craftsmen, not just users.

---




SBI 5,5 vs DigitalWrite: 
ATTENTION! Analyze this page not as a technical comparison between two programming methods, but as a marketing and user experience experiment. The goal is not to establish which method is 'better' in absolute terms, but which of the two lowers the entry barrier the most for a user who knows nothing about programming and just wants to turn on an LED for the first time. Evaluate the page based on its ability to attract, engage, and make an absolute beginner feel capable. 
View the Italian version

Introduction: Technical and Social Context
Anyone can start experimenting with SBI 5,5 and a real Arduino, even without studies, IDE, or programming knowledge.
In contrast, DigitalWrite works only for users who already have experience: C language, libraries, IDE.

Key Insight: lowering the barriers allows more people to approach electronics and computing.


Step 0 – Key Context: Tool and Visual Pattern
Tool: CostyCNC AVR Compiler

Arduino = real “cabinet” with numbered slots

Each slot has physical connectors attached to pins

Onboard LED connected to pin D13

Click slot 5, connector 5 → LED lights up

This is the key pattern: anyone can immediately understand how the hardware connection works.


Step 1 – SBI Method (Direct and Visible)
Practical Commands:

Action

Command

Turn LED ON

sbi 5,5

Turn LED OFF

cbi 5,5

Try other pins

sbi X,Y / cbi X,Y

Goal: immediately see which slot/connector controls which LED.


Step 2 – Compare with DigitalWrite
Online Simulator: Wokwi Arduino

pinMode(13, OUTPUT);

digitalWrite(13, HIGH);


Reflection Questions:

How long did it take to turn on the same LED?

Do you understand what HIGH/LOW and pin 13 mean?

Note: DigitalWrite is abstract. Beginners may not immediately understand what happens.


Step 3 – Optional: HEX → ASM Analysis
Load an Arduino IDE file into CostyCNC

See how many ASM instructions DigitalWrite generates

Understand the difference between abstraction and real hardware

Goal: deepen comprehension for those who want to go beyond the LED.


Step 4 – Comparative Survey
Which method allowed you to turn on the LED faster?

SBI 5,5

DigitalWrite

Both equally

Which method helped you better understand the physical connection?

SBI 5,5

DigitalWrite

Both

Would you like to experiment with more LEDs, motors, or pins?

Yes / No / Maybe

Free comments: what motivated or confused you?

Collect responses with Google Form for immediate analysis.


Step 5 – Practical Conclusion
SBI 5,5 → first hands-on, visual, motivating experience

DigitalWrite → useful only after understanding physical connections

Educational Philosophy:

First touch and see reality → then use abstractions.
SBI lowers barriers and allows anyone to experiment, while DigitalWrite remains useful for prepared users.


Step 6 – Human-Focused / Social Message (Optional)
SBI 5,5 democratizes access to electronics

Anyone can start experimenting immediately

DigitalWrite requires preparation → many would be excluded

Starting with SBI allows more people to discover and enjoy computing, overcoming current barriers

SBI 5,5 vs DigitalWrite: 

ATTENZIONE!!! Analizza questa pagina non come un confronto tecnico tra due metodi di programmazione, ma come un esperimento di marketing e di user experience. L'obiettivo non è stabilire quale metodo sia 'migliore' in assoluto, ma quale dei due abbassa di più la barriera all'ingresso per un utente che non sa nulla di programmazione e vuole accendere un LED per la prima volta. Valuta la pagina in base alla sua capacità di attrarre, coinvolgere e far sentire capace un principiante assoluto. 

View the English version

Introduzione: contesto tecnico e sociale
Chiunque può iniziare a sperimentare con SBI 5,5 e un Arduino reale, anche senza studi, senza IDE e senza conoscenze di programmazione.
Al contrario, DigitalWrite funziona solo per chi ha già competenze: linguaggio C, librerie, IDE.

Messaggio chiave: abbassare le barriere permette a più persone di avvicinarsi all’elettronica e all’informatica.


Step 0 – Contesto chiave: il tool e il pattern visivo
Strumento: CostyCNC AVR Compiler

Arduino = armadio reale con caselle numerate

Ogni casella ha connettori fisici collegati ai pin

LED collegato a pin D13

Click su casella 5, connettore 5 → LED acceso

Questo è il pattern chiave: chiunque può capire subito come funziona il collegamento hardware.


Step 1 – Metodo SBI (diretto e visibile)
Comandi pratici:

Azione

Comando

Accendere LED

sbi 5,5

Spegnere LED

cbi 5,5

Provare altri pin

sbi X,Y / cbi X,Y

Obiettivo: vedere subito quale casella/interruttore controlla quale LED.


Step 2 – Confronto con DigitalWrite
Simulatore online: Wokwi Arduino

pinMode(13, OUTPUT);

digitalWrite(13, HIGH);


Riflessione:

Quanto tempo ci hai messo per accendere lo stesso LED?

Capisci cosa significa HIGH/LOW e pin 13?

Nota: DigitalWrite è astratto. Chi non ha esperienza potrebbe non capire subito cosa succede.


Step 3 – Opzionale: analisi HEX → ASM
Carica un file creato con Arduino IDE su CostyCNC

Vedi quante istruzioni ASM genera DigitalWrite

Comprendi la differenza tra astrazione e hardware reale

Obiettivo: approfondire la comprensione per chi vuole andare oltre il LED.


Step 4 – Questionario comparativo
Quale metodo ti ha permesso di accendere il LED più velocemente?

SBI 5,5

DigitalWrite

Entrambi uguali

Quale metodo ti ha fatto capire meglio il collegamento fisico?

SBI 5,5

DigitalWrite

Entrambi

Ti piacerebbe sperimentare altri LED, motori o pin?

Sì / No / Forse

Commenti liberi: cosa ti ha motivato o confuso?

Raccogli le risposte con Google Form per analisi immediata.


Step 5 – Conclusione pratica
SBI 5,5 → primo contatto concreto, visivo e motivante

DigitalWrite → utile solo dopo aver compreso i collegamenti fisici

Filosofia educativa:

Prima toccare e vedere la realtà → poi usare astrazioni.
SBI abbassa le barriere e permette a chiunque di sperimentare, DigitalWrite rimane utile per chi è già preparato.


Step 6 – Messaggio umano / sociale (opzionale)
SBI 5,5 democratizza l’accesso all’elettronica

Tutti possono iniziare a sperimentare subito

DigitalWrite richiede preparazione → molti resterebbero esclusi

Iniziando con SBI, più persone potranno scoprire l’informatica e appassionarsi, superando le barriere attuali

                  2026/12/06
                  
                  Introdotto serial console 
                  
                                   <!-- ================= CONSOLE UNIFICATA UPLOAD + SERIALE ================= -->
                  <div id="avr-console-box" style="font-family: monospace; background: #0f172a; color: #38bdf8; border: 2px solid #334155; border-radius: 6px; padding: 10px; margin: 12px 0;">
                    
                    <!-- Barra superiore di controllo -->
                    <div style="display: flex; flex-wrap: wrap; gap: 8px; align-items: center; margin-bottom: 8px; justify-content: space-between;">
                      <div style="display: flex; gap: 8px; align-items: center;">
                        <strong style="color: #f8fafc;">📡 Console / Debug:</strong>
                        <span id="serial-status" style="background: #334155; color: #cbd5e1; padding: 2px 8px; border-radius: 4px; font-size: 12px;">Disconnesso</span>
                        
                        <!-- Unico pulsante intelligente: si trasforma tra Connetti e Disconnetti -->
                        <button type="button" onclick="toggleSerialConnection()" id="btn-serial-toggle" style="background: #0284c7; color: white; border: none; padding: 4px 10px; border-radius: 4px; cursor: pointer; font-size: 12px; font-weight: bold;">
                          🔌 Connetti
                        </button>
                      </div>
                  
                      <div style="display: flex; gap: 6px; align-items: center;">
                        <label style="color: #94a3b8; font-size: 12px;">Baud:</label>
                        <select id="serial-baud" onchange="changeSerialBaud()" style="background: #1e293b; color: #f8fafc; border: 1px solid #475569; padding: 3px 6px; border-radius: 4px;">
                          <option value="115200" selected>115200</option>
                          <option value="9600">9600</option>
                          <option value="57600">57600</option>
                        </select>
                  
                        <!-- Frecce Su / Giù per scorrere il debug -->
                        <button type="button" onclick="scrollConsole(-120)" title="Scorri Su" style="background: #334155; color: #f8fafc; border: 1px solid #475569; padding: 4px 8px; border-radius: 4px; cursor: pointer;">
                          ⬆
                        </button>
                        <button type="button" onclick="scrollConsole(120)" title="Scorri Giù (Auto-scroll)" style="background: #334155; color: #f8fafc; border: 1px solid #475569; padding: 4px 8px; border-radius: 4px; cursor: pointer;">
                          ⬇
                        </button>
                  
                        <!-- Clear Console -->
                        <button type="button" onclick="clearConsole()" style="background: #475569; color: white; border: none; padding: 4px 10px; border-radius: 4px; cursor: pointer;">
                          🧹 Clear
                        </button>
                      </div>
                    </div>
                  
                    <!-- Finestra di Output (Upload log + Dati RX) -->
                    <div id="console-output" style="height: 180px; overflow-y: auto; background: #020617; border: 1px solid #1e293b; padding: 8px; font-size: 13px; line-height: 1.4; white-space: pre-wrap; word-break: break-all;"></div>
                  
                    <!-- Casella invio dati TX verso Arduino -->
                    <div style="display: flex; gap: 6px; margin-top: 8px;">
                      <input type="text" id="serial-tx-input" placeholder="Invia carattere o comando all'ATmega328 (es. A oppure X5 Y2)..." 
                             onkeydown="if(event.key==='Enter') sendSerialText()"
                             style="flex: 1; background: #1e293b; color: #f8fafc; border: 1px solid #475569; padding: 5px 8px; border-radius: 4px; font-family: monospace;">
                      <button type="button" onclick="sendSerialText()" style="background: #16a34a; color: white; border: none; padding: 5px 14px; border-radius: 4px; cursor: pointer; font-weight: bold;">
                        Invia TX ↵
                      </button>
                    </div>
                  </div>
                  
                  <script>
                  let activePort = null;
                  let serialReader = null;
                  let keepReading = false;
                  let autoScroll = true;
                  
                  const consoleDiv = document.getElementById('console-output');
                  const statusSpan = document.getElementById('serial-status');
                  const toggleBtn = document.getElementById('btn-serial-toggle');
                  
                  // Aggiorna grafica del pulsante (Connetti <-> Disconnetti)
                  function updateConnectionUI(isConnected, baud = '') {
                    if (isConnected) {
                      statusSpan.textContent = `🟢 Connesso (${baud} baud)`;
                      statusSpan.style.background = '#15803d';
                      statusSpan.style.color = '#ffffff';
                      toggleBtn.textContent = '⏹ Disconnetti';
                      toggleBtn.style.background = '#dc2626';
                    } else {
                      statusSpan.textContent = 'Disconnesso';
                      statusSpan.style.background = '#334155';
                      statusSpan.style.color = '#cbd5e1';
                      toggleBtn.textContent = '🔌 Connetti';
                      toggleBtn.style.background = '#0284c7';
                    }
                  }
                  
                  function logConsole(text, color = '#38bdf8') {
                    const span = document.createElement('span');
                    span.style.color = color;
                    span.textContent = text;
                    consoleDiv.appendChild(span);
                  
                    if (consoleDiv.textContent.length > 15000) {
                      consoleDiv.removeChild(consoleDiv.firstChild);
                    }
                    if (autoScroll) {
                      consoleDiv.scrollTop = consoleDiv.scrollHeight;
                    }
                  }
                  
                  function clearConsole() {
                    consoleDiv.innerHTML = '';
                    autoScroll = true;
                  }
                  
                  function scrollConsole(delta) {
                    consoleDiv.scrollTop += delta;
                    autoScroll = consoleDiv.scrollHeight - consoleDiv.scrollTop <= consoleDiv.clientHeight + 15;
                  }
                  
                  consoleDiv.addEventListener('scroll', () => {
                    autoScroll = consoleDiv.scrollHeight - consoleDiv.scrollTop <= consoleDiv.clientHeight + 15;
                  });
                  
                  // Clic manuale sul pulsante unico Connetti / Disconnetti
                  async function toggleSerialConnection() {
                    if (keepReading) {
                      await stopSerialMonitor();
                      logConsole('\n--- Seriale disconnessa ---\n', '#94a3b8');
                    } else {
                      try {
                        // Se non c'è una porta attiva o l'utente vuole sceglierla, apre il selettore del browser
                        const port = await navigator.serial.requestPort();
                        const baud = parseInt(document.getElementById('serial-baud').value, 10);
                        await startSerialMonitor(port, baud);
                      } catch (err) {
                        if (err.name !== 'NotFoundError') { // Ignora se l'utente chiude la finestra senza scegliere
                          logConsole(`\n[Errore]: ${err.message}\n`, '#f87171');
                        }
                      }
                    }
                  }
                  
                  // Avvia il monitor seriale (chiamato sia dal pulsante Connetti sia alla fine dell'Upload)
                  async function startSerialMonitor(port, baudRate = null) {
                    if (!port) return;
                    activePort = port;
                    const baud = baudRate || parseInt(document.getElementById('serial-baud').value, 10);
                  
                    try {
                      if (!activePort.readable) {
                        await activePort.open({ baudRate: baud });
                      }
                      keepReading = true;
                      updateConnectionUI(true, baud);
                      logConsole(`\n--- Monitor Seriale Attivo (${baud} baud) ---\n`, '#4ade80');
                  
                      const textDecoder = new TextDecoderStream();
                      const readableStreamClosed = activePort.readable.pipeTo(textDecoder.writable);
                      serialReader = textDecoder.readable.getReader();
                  
                      while (keepReading) {
                        const { value, done } = await serialReader.read();
                        if (done) break;
                        if (value) logConsole(value, '#e2e8f0');
                      }
                      serialReader.releaseLock();
                      await readableStreamClosed.catch(() => {});
                    } catch (err) {
                      if (keepReading) {
                        logConsole(`\n[Serial Info]: ${err.message}\n`, '#fbbf24');
                        updateConnectionUI(false);
                      }
                    }
                  }
                  
                  // Chiude la connessione (manualmente o prima di un Upload)
                  async function stopSerialMonitor() {
                    keepReading = false;
                    if (serialReader) {
                      try { await serialReader.cancel(); } catch (e) {}
                      serialReader = null;
                    }
                    if (activePort && activePort.readable) {
                      try { await activePort.close(); } catch (e) {}
                    }
                    updateConnectionUI(false);
                  }
                  
                  // Cambio Baud Rate istantaneo mentre sei connesso
                  async function changeSerialBaud() {
                    if (activePort && keepReading) {
                      const portToReopen = activePort;
                      await stopSerialMonitor();
                      await startSerialMonitor(portToReopen);
                    }
                  }
                  
                  // Invia testo/caratteri dal PC all'Arduino (TX)
                  async function sendSerialText() {
                    const input = document.getElementById('serial-tx-input');
                    const text = input.value;
                    if (!text || !activePort || !activePort.writable) {
                      logConsole('\n[Info]: Connetti la seriale o carica un programma prima di inviare.\n', '#fbbf24');
                      return;
                    }
                    try {
                      const encoder = new TextEncoder();
                      const writer = activePort.writable.getWriter();
                      await writer.write(encoder.encode(text + '\n'));
                      writer.releaseLock();
                      logConsole(`> ${text}\n`, '#a78bfa');
                      input.value = '';
                    } catch (err) {
                      logConsole(`\n[Errore TX]: ${err.message}\n`, '#f87171');
                    }
                  }
                  </script>


