# 🎛️ Veamos cómo suena — descargas

Simulador de técnico de eventos: sonido, luces y pantallas, con Don Rigo de jefe. Se juega solo o en coop con un amigo.

## ⬇️ Descargar (siempre la última versión · 0.9.0)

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
2. Uno entra a **Jugar con otro PC → Crear sala**. La sala muestra su IP.
3. El otro entra a **Jugar con otro PC**, escribe esa IP y le da **Unirse**.

- **Misma casa (mismo wifi):** funciona tal cual.
- **Por internet:** lo más fácil y seguro es que los dos instalen [Tailscale](https://tailscale.com) (gratis). El anfitrión le pasa al amigo su IP de Tailscale (empieza con `100.`).
- Si aparece un aviso del firewall al crear la sala: permitir en **Redes privadas**.

## 🆕 Novedades de la 0.9.0

- **El truss de luces trae 3 PAR LED y 2 cabezas móviles.** Cada uno responde en su propio botón SCANNER.
- **Cada foco tiene su menú**, arriba de la escalera: dirección DMX (1, 17, 33...) y, en las cabezas, modo de **16 o 24 canales**. Llegan sin configurar: ese es el desafío del iluminador.
- Si dos focos se pisan los canales, se mueven juntos. El menú muestra en rojo quién choca con quién.
- **Cada partida es distinta:** Don Rigo cambia el pedido. Parlantes en MONO o en L y R, en qué canal va cada micrófono, a qué lado va el stagebox, en qué orden van los focos y qué visual sale al aire.
- Los parlantes tienen salida **LINK**, para seguir de uno al otro en MONO.
- Un poco más de tiempo para montar.
- Para jugar coop, **los dos** tienen que bajar esta versión.

## 🔄 Actualizar

Vuelve a bajar el juego desde esta misma página: siempre trae la última versión.

## 🔒 Seguridad

- El juego no se conecta a internet por su cuenta. Solo usa la red cuando juegas coop (UDP, puerto 24680, directo entre los dos PC).
- Las sumas SHA-256 de los zips están en [`descargas/SHA256SUMS.txt`](descargas/SHA256SUMS.txt), para comprobar que el archivo no fue alterado.
