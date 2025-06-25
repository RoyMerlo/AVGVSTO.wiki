Welcome to the AVGVSTO wiki!

<html><head></head><body><p><strong>Home.md</strong></p>
<h1>AVGVSTO USB - Home</h1>
<p><strong>AVGVSTO USB</strong> è un'applicazione Python con interfaccia grafica Tkinter, progettata da <strong>Roy Merlo &amp; RPX</strong> per proteggere file e cartelle tramite cifratura AES e autenticazione con chiave USB fisica.</p>
<ul>
<li>
<p>🔗 <a href="https://roymerlo.github.io/AVGVSTO-SITE/#home">Sito ufficiale</a></p>
</li>
<li>
<p>📂 <a href="https://github.com/RoyMerlo/AVGVSTO-USB">Repository GitHub</a></p>
</li>
</ul>
<hr>
<h2>Funzionalità principali</h2>
<ul>
<li>
<p>Protezione tramite <strong>USB registrata</strong></p>
</li>
<li>
<p><strong>Cifratura AES</strong> avanzata (CBC + PBKDF2)</p>
</li>
<li>
<p><strong>Blocco accesso</strong> dopo 3 tentativi errati</p>
</li>
<li>
<p><strong>Cancellazione sicura</strong> dei file originali</p>
</li>
</ul>
<hr>
<h2>Licenza</h2>
<p>Rilasciato sotto licenza <strong>GNU General Public License (GPL)</strong>.</p>
<hr>
<h2>Autori</h2>
<ul>
<li>
<p><strong>Roy Merlo</strong></p>
</li>
<li>
<p><strong>RPX</strong></p>
</li>
</ul>
<hr>
<h2>Supporto</h2>
<ul>
<li>
<p>Apri una issue su GitHub: <a href="https://github.com/RoyMerlo/AVGVSTO-USB/issues">https://github.com/RoyMerlo/AVGVSTO-USB/issues</a></p>
</li>
<li>
<p>Sito: <a href="https://roymerlo.github.io/AVGVSTO-SITE/#home">roymerlo.github.io/AVGVSTO-SITE</a></p>
</li>
</ul>
<hr>
<p><strong>powered by RoyMerlo &amp; RPX @</strong></p>
<hr>
<p><strong>Installazione.md</strong></p>
<h1>Installazione</h1>
<h2>Requisiti</h2>
<ul>
<li>
<p>Python 3.8 o superiore</p>
</li>
<li>
<p>Sistema operativo: Windows/Linux/Mac</p>
</li>
</ul>
<h2>Dipendenze</h2>
<p>Installa i moduli richiesti:</p>
<pre><code class="language-bash">pip install pycryptodome psutil
</code></pre>
<h2>Avvio</h2>
<p>Clona il repository e avvia l'app:</p>
<pre><code class="language-bash">git clone https://github.com/RoyMerlo/AVGVSTO-USB.git
cd AVGVSTO-USB
python avgvsto_usb.py
</code></pre>
<hr>
<h2>File generati</h2>

Nome File | Descrizione
-- | --
*.enc | File cifrati
usb_secure.key | Identificatore USB cifrato
attempts.txt | Tentativi errati (blocco dopo 3)


<p><strong>Uso.md</strong></p>
<h1>Uso dell'app AVGVSTO USB</h1>
<h2>Interfaccia</h2>
<ul>
<li>
<p><strong>Configura USB</strong>: registra la chiave fisica</p>
</li>
<li>
<p><strong>Cifra File</strong>: cifra uno o più file o una cartella</p>
</li>
<li>
<p><strong>Decifra File</strong>: decifra i file cifrati (.enc)</p>
</li>
<li>
<p><strong>Aggiorna USB</strong>: cambia USB autorizzata</p>
</li>
</ul>
<h2>Sicurezza</h2>
<ul>
<li>
<p>La password è protetta da <strong>SHA-256</strong></p>
</li>
<li>
<p>Cifratura con <strong>AES CBC + PBKDF2 (500.000 iterazioni)</strong></p>
</li>
<li>
<p>Dopo 3 errori, l'accesso viene <strong>bloccato</strong></p>
</li>
<li>
<p>I file originali vengono <strong>cancellati in modo sicuro</strong></p>
</li>
</ul>
<p><strong>Sicurezza.md</strong></p>
<h1>Sicurezza AVGVSTO USB</h1>
<h2>Protezione USB</h2>
<ul>
<li>
<p>Ogni sessione richiede la presenza della <strong>USB registrata</strong></p>
</li>
<li>
<p>Il file <code>usb_secure.key</code> è cifrato e legato all'hardware USB</p>
</li>
</ul>
<h2>Cifratura avanzata</h2>
<ul>
<li>
<p>AES a 256 bit, modalità <strong>CBC</strong></p>
</li>
<li>
<p>Chiavi generate con <strong>PBKDF2</strong> (500.000 iterazioni)</p>
</li>
<li>
<p>Password hashata con <strong>SHA-256</strong></p>
</li>
</ul>
<h2>Tentativi limitati</h2>
<ul>
<li>
<p>L'app permette <strong>3 tentativi di password</strong></p>
</li>
<li>
<p>Dopo 3 errori viene mostrato un messaggio di <strong>blocco accesso</strong></p>
</li>
</ul>
<h2>Cancellazione sicura</h2>
<ul>
<li>
<p>I file originali vengono <strong>sovrascritti e poi eliminati</strong></p>
</li>
<li>
<p>Nessuna possibilità di recupero tramite software di recupero</p>
</li>
</ul>
<p><strong>FAQ.md</strong></p>
<h1>Domande Frequenti (FAQ)</h1>
<h3>💳 Posso usare qualsiasi chiavetta USB?</h3>
<p>Sì, ma dopo la registrazione diventerà <strong>necessaria</strong> per la decifratura.</p>
<h3>❌ Ho dimenticato la password, cosa posso fare?</h3>
<p>Niente. Per sicurezza, non è previsto il recupero.</p>
<h3>❓ Posso cambiare la chiave USB?</h3>
<p>Sì, con il pulsante <strong>Aggiorna USB</strong>.</p>
<h3>🚫 Cosa succede dopo 3 errori?</h3>
<p>L'app blocca l'accesso e disabilita la decifratura.</p>
<p><strong>Autori.md</strong></p>
<h1>Autori</h1>
<h3>Roy Merlo</h3>
<ul>
<li>
<p>GitHub: <a href="https://github.com/RoyMerlo">https://github.com/RoyMerlo</a></p>
</li>
</ul>
<h3>RPX</h3>
<ul>
<li>
<p>Collaboratore diretto al progetto AVGVSTO USB</p>
</li>
</ul>
<hr>
<h3>powered by RoyMerlo &amp; RPX @</h3></body></html>**Home.md**

# AVGVSTO USB - Home

**AVGVSTO USB** è un'applicazione Python con interfaccia grafica Tkinter, progettata da **Roy Merlo & RPX** per proteggere file e cartelle tramite cifratura AES e autenticazione con chiave USB fisica.

* 🔗 [[Sito ufficiale](https://roymerlo.github.io/AVGVSTO-SITE/#home)](https://roymerlo.github.io/AVGVSTO-SITE/#home)
* 📂 [[Repository GitHub](https://github.com/RoyMerlo/AVGVSTO-USB)](https://github.com/RoyMerlo/AVGVSTO-USB)

---

## Funzionalità principali

* Protezione tramite **USB registrata**
* **Cifratura AES** avanzata (CBC + PBKDF2)
* **Blocco accesso** dopo 3 tentativi errati
* **Cancellazione sicura** dei file originali

---

## Licenza

Rilasciato sotto licenza **GNU General Public License (GPL)**.

---

## Autori

* **Roy Merlo**
* **RPX**

---

## Supporto

* Apri una issue su GitHub: [https://github.com/RoyMerlo/AVGVSTO-USB/issues](https://github.com/RoyMerlo/AVGVSTO-USB/issues)
* Sito: [[roymerlo.github.io/AVGVSTO-SITE](https://roymerlo.github.io/AVGVSTO-SITE/#home)](https://roymerlo.github.io/AVGVSTO-SITE/#home)

---

**powered by RoyMerlo & RPX @**

---

**Installazione.md**

# Installazione

## Requisiti

* Python 3.8 o superiore
* Sistema operativo: Windows/Linux/Mac

## Dipendenze

Installa i moduli richiesti:

```bash
pip install pycryptodome psutil
```

## Avvio

Clona il repository e avvia l'app:

```bash
git clone https://github.com/RoyMerlo/AVGVSTO-USB.git
cd AVGVSTO-USB
python avgvsto_usb.py
```

---

## File generati

| Nome File        | Descrizione                      |
| ---------------- | -------------------------------- |
| `*.enc`          | File cifrati                     |
| `usb_secure.key` | Identificatore USB cifrato       |
| `attempts.txt`   | Tentativi errati (blocco dopo 3) |

**Uso.md**

# Uso dell'app AVGVSTO USB

## Interfaccia

* **Configura USB**: registra la chiave fisica
* **Cifra File**: cifra uno o più file o una cartella
* **Decifra File**: decifra i file cifrati (.enc)
* **Aggiorna USB**: cambia USB autorizzata

## Sicurezza

* La password è protetta da **SHA-256**
* Cifratura con **AES CBC + PBKDF2 (500.000 iterazioni)**
* Dopo 3 errori, l'accesso viene **bloccato**
* I file originali vengono **cancellati in modo sicuro**

**Sicurezza.md**

# Sicurezza AVGVSTO USB

## Protezione USB

* Ogni sessione richiede la presenza della **USB registrata**
* Il file `usb_secure.key` è cifrato e legato all'hardware USB

## Cifratura avanzata

* AES a 256 bit, modalità **CBC**
* Chiavi generate con **PBKDF2** (500.000 iterazioni)
* Password hashata con **SHA-256**

## Tentativi limitati

* L'app permette **3 tentativi di password**
* Dopo 3 errori viene mostrato un messaggio di **blocco accesso**

## Cancellazione sicura

* I file originali vengono **sovrascritti e poi eliminati**
* Nessuna possibilità di recupero tramite software di recupero

**FAQ.md**

# Domande Frequenti (FAQ)

### 💳 Posso usare qualsiasi chiavetta USB?

Sì, ma dopo la registrazione diventerà **necessaria** per la decifratura.

### ❌ Ho dimenticato la password, cosa posso fare?

Niente. Per sicurezza, non è previsto il recupero.

### ❓ Posso cambiare la chiave USB?

Sì, con il pulsante **Aggiorna USB**.

### 🚫 Cosa succede dopo 3 errori?

L'app blocca l'accesso e disabilita la decifratura.

**Autori.md**

# Autori

### Roy Merlo

* GitHub: [https://github.com/RoyMerlo](https://github.com/RoyMerlo)


---

### powered by RoyMerlo & RPX @
