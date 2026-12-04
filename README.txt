# Automatizador judicial — prototipo inicial

## Contenido
- `app.py`: aplicación Streamlit con formulario individual y carga masiva Excel.
- `plantilla_auto.docx`: plantilla original recibida.
- `requirements.txt`: dependencias Python.
- `salida/`: carpeta de documentos generados.

## Requisitos
1. Python 3.10 o superior.
2. Microsoft Word o LibreOffice para abrir DOCX.
3. LibreOffice instalado para generar PDF localmente.

## Instalación en Windows
1. Descomprime el ZIP en una carpeta de tu computador.
2. Abre esa carpeta en Visual Studio Code.
3. Abre Terminal > New Terminal.
4. Ejecuta:

```bash
python -m venv .venv
.venv\Scripts\activate
pip install -r requirements.txt
```

5. Ejecuta la aplicación:

```bash
streamlit run app.py
```

6. Se abrirá la aplicación en el navegador, normalmente en `http://localhost:8501`.

## Uso
- Pestaña “Un auto”: llena el formulario y pulsa GENERAR DOCUMENTO.
- Pestaña “Varios autos”: descarga la plantilla Excel, completa una fila por proceso, súbela y pulsa GENERAR TODOS LOS DOCUMENTOS.

## Importante: revisión y firmas
Este es un prototipo técnico, no un sistema institucional certificado. La plantilla puede contener imágenes o elementos gráficos de firma. Su conservación visual no equivale a una firma electrónica válida ni demuestra que una persona haya firmado el nuevo documento. No se debe reutilizar una imagen de firma para aparentar una nueva aprobación. La firma debe incorporarse mediante el mecanismo institucional autorizado por sus titulares. Verifica la autorización y el procedimiento del despacho antes de usar cualquier plantilla que contenga firmas.

## Revisión del formato
El prototipo reemplaza el contenido de párrafos de la plantilla. Aunque intenta conservar el formato del primer fragmento de cada párrafo, los párrafos que combinan varios estilos pueden requerir ajuste. Compara cada DOCX/PDF generado con el original antes de utilizarlo. La conversión a PDF se ejecuta localmente mediante LibreOffice.
