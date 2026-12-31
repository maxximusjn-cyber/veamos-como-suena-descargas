# 🎛️ Veamos cómo suena — descargas

Simulador de técnico de eventos: sonido, luces y pantallas, con Don Rigo de jefe. Se juega solo o en coop con un amigo.

## ⬇️ Descargar (siempre la última versión · 0.12.0)

| Tu computador | Descarga |
|---|---|
| 🪟 **Windows** | [VeamosComoSuena-Windows.zip](https://github.com/maxximusjn-cyber/veamos-como-suena-descargas/raw/main/descargas/VeamosComoSuena-Windows.zip) |
| 🍎 **Mac** | [VeamosComoSuena-Mac.zip](https://github.com/maxximusjn-cyber/veamos-como-suena-descargas/raw/main/descargas/VeamosComoSuena-Mac.zip) |
| 🐧 **Linux** | [VeamosComoSuena-Linux.zip](https://github.com/maxximusjn-cyber/veamos-como-suena-descargas/raw/main/descargas/VeamosComoSuena-Linux.zip) |

## ▶️ Cómo abrirlo

- **Windows:** descomprime el zip y abre `VeamosComoSuena.exe`.
  Si sale «Windows protegió su PC», haz clic en **Más información** y luego en **Ejecutar de todas formas**.
  (Sale porque el juego todavía no tiene la firma de pago de Microsoft, no porque tenga algo malo).
- **Mac:** descomprime el zip y arrastra **Veamos cómo suena** a **Aplicaciones**.
  Como el juego aún no tiene la firma de pago de Apple, macOS dice que está «dañado». **No lo está**: solo hay que decirle a tu Mac que confías en él, una sola vez:
  1. Abre la app **Terminal** (Cmd + Espacio, escribe *Terminal*, Enter).
  2. Escribe esto, **con un espacio al final y sin apretar Enter**: `xattr -cr `
  3. **Arrastra** el juego desde Aplicaciones a la ventana de Terminal (se escribe solo su ubicación) y aprieta **Enter**.
  4. Listo: ábrelo normal con doble clic. Las próximas veces abre directo.
- **Linux:** descomprime y abre `VeamosComoSuena.x86_64`.

## 🤝 Jugar con un amigo

1. Los dos bajan el juego desde esta página y lo abren.
2. Uno entra a **Coop con amigos (otro PC) → Crear sala**. La sala muestra su IP.
3. El otro entra a **Coop con amigos (otro PC)**, escribe esa IP y le da **Unirse**.

- **Misma casa (mismo wifi):** funciona tal cual.
- **Por internet:** lo más fácil y seguro es que los dos instalen [Tailscale](https://tailscale.com) (gratis). El anfitrión le pasa al amigo su IP de Tailscale (empieza con `100.`).
- Si aparece un aviso del firewall al crear la sala: permitir en **Redes privadas**.

## 🆕 Novedades de la 0.12.0

- **Los técnicos ahora tienen cabeza de conector:** sonido es un **XLR**, iluminación un **DMX de 5 pines** y visuales un **HDMI**. En coop reconoces a cada compañero desde lejos.
- **Personajes nuevos:** Don Rigo, la banda, los festejados y el público tienen cuerpo, cara y manos de verdad. Caminan, pestañean, hablan, tocan y bailan.
- **Coop:** ves a tu compañero caminar, agacharse, subir la escalera y llevar los equipos y los cables en las manos.
- **Eliges tu rol viendo al personaje**, y la sala coop muestra al equipo completo.
- **Cada micrófono es uno solo:** en la maleta, en el atril, en la mano de alguien o suelto. Quien canta lo saca de su atril con su cable y lo devuelve al final; si nadie lo puso, se queda sin micrófono.
- Para jugar coop, **los dos** tienen que bajar esta versión.

### De la 0.11.0

- **Interfaz nueva completa.** Portada (se sube el general y se prende el escenario), menú, elección de pega con foto de cada lugar, roles, ajustes por pestañas, sala coop, carga, pausa y boleta de papel con timbre.
- **Fondos nuevos:** cámara baja, al lado del escenario, en los cinco lugares del juego.
- **Pantalla de juego más clara:** teclas dibujadas, orden de trabajo con avance, lo que sigue y cuánta huincha te queda.
- **Sonidos nuevos** de botones (interruptores de equipo), avisos y música del menú en estéreo.
- El juego recuerda tu **mejor pago** en cada pega.

## 🔄 Actualizar

Vuelve a bajar el juego desde esta misma página: siempre trae la última versión.

## 🔒 Seguridad

- El juego no se conecta a internet por su cuenta. Solo usa la red cuando juegas coop (UDP, puerto 24680, directo entre los dos PC).
- Letra: Barlow, de Jeremy Tribby (licencia SIL Open Font 1.1).
- Las sumas SHA-256 de los zips están en [`descargas/SHA256SUMS.txt`](descargas/SHA256SUMS.txt), para comprobar que el archivo no fue alterado.
