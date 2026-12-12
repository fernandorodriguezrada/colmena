<p align="center">
  <img src="docs/assets/banner.svg" alt="La Colmena de la Vida — Sistema de Informes PDF" width="100%">
</p>

<p align="center">
  <strong>Gestión de beneficiarios y compositor modular de informes PDF institucionales para La Colmena de la Vida.</strong>
</p>

<p align="center">
  <a href="#vistas-del-sistema">Vistas</a> ·
  <a href="#flujo-de-trabajo">Flujo</a> ·
  <a href="#componentes-del-editor">Componentes</a> ·
  <a href="#instalación-local">Instalación</a> ·
  <a href="#identidad-visual">Identidad visual</a>
</p>

---

## Qué resuelve

El sistema reemplaza la edición manual de documentos institucionales por un asistente guiado de 5 pasos. Permite registrar beneficiarios, componer informes en un lienzo tamaño Carta (`816×1056 px`) con vista previa en vivo, guardar plantillas reutilizables y exportar un PDF membretado listo para archivo o entrega.

## Vistas del sistema

<table>
  <tr>
    <td width="50%">
      <img src="docs/assets/screenshot-home.png" alt="Pantalla principal de La Colmena de la Vida">
      <p align="center"><sub>Panel principal: creación de informes y consulta de historial</sub></p>
    </td>
    <td width="50%">
      <img src="docs/assets/screenshot-paso1.png" alt="Paso 1: selección y registro de beneficiarios">
      <p align="center"><sub>Paso 1: búsqueda o registro de beneficiarios por cédula</sub></p>
    </td>
  </tr>
</table>

## Flujo de trabajo

| Paso | Ruta | Función |
| :--- | :--- | :--- |
| **1. Beneficiario** | `?action=paso1` | Búsqueda en vivo o registro de nuevo beneficiario (`nombre`, `cedula`). |
| **2. Tipo / Plantilla** | `?action=paso2` | Selección de tipo de informe (*Seguimiento Social*, *Evaluación Médica*, *Reporte de Incidencia* o personalizado) o carga de plantilla guardada. |
| **3. Contexto** | `?action=paso3` | Registro de motivo, observaciones generales y responsable (`elaborado_por`). |
| **4. Editor modular** | `?action=paso4` | Composición drag-and-drop sobre lienzo Carta con control de capas (`detras`, `inline`, `delante`). |
| **5. Exportación PDF** | `?action=finalizar` | Renderizado con Dompdf sobre el membrete institucional (`assets/img/pagina.png`) y almacenamiento en `pdf/{beneficiario_id}/`. |

Adicionalmente, `?action=buscar` ofrece consulta de historial de beneficiarios y descarga directa de PDFs generados mediante `api_beneficiarios`, `api_buscar_informes` y `ver_pdf`.

## Componentes del editor

La fábrica de componentes (`ComponenteFactory.php`, documentada en detalle en [README_COMPONENTES.md](README_COMPONENTES.md)) soporta 8 bloques:

- **Texto (`text`)**: párrafos y encabezados con alineación y formato.
- **Tabla (`table`)**: filas y columnas editables para datos estructurados.
- **Gráfica (`chart`)**: pastel, barras o líneas generadas en SVG y rasterizadas a JPG con ImageMagick (`convert`) para compatibilidad con Dompdf.
- **Imagen (`image`)** y **Collage (`collage`)**: inserción de fotografías individuales o en cuadrícula.
- **Firma (`firma`)**: bloque formal de firma y cargo.
- **Espacio (`espacio`)** y **Salto de página (`pagina`)**: control fino de paginación.

## Stack técnico

- **Backend:** PHP 8.4, enrutador MVC propio (`app/router.php`), PDO + MariaDB 11.8.
- **PDF y gráficos:** `dompdf/dompdf` (`^3.0`), ImageMagick (`convert`) para rasterizado de gráficas.
- **Frontend:** Tailwind CSS, Font Awesome 6.4, JavaScript vanilla.
- **Entorno local:** DDEV (`nginx-fpm` + `mariadb:11.8` + Adminer).

## Instalación local

### Con DDEV (recomendado)

```bash
git clone https://github.com/fernandorodriguezrada/colmena.git
cd colmena
composer install
ddev start
ddev import-db --file=sql/schema.sql
ddev exec php migrate.php
```

### Variables de entorno (fuera de DDEV)

La conexión a MariaDB lee estas variables (por defecto `db` para entorno DDEV):

| Variable | Descripción | Valor por defecto |
| :--- | :--- | :--- |
| `DDEV_DB_HOST` | Host de MariaDB | `db` |
| `DDEV_DB_NAME` | Nombre de la base de datos | `db` |
| `DDEV_DB_USER` | Usuario | `db` |
| `DDEV_DB_PASSWORD` | Contraseña | `db` |

## Identidad visual

<p align="center">
  <img src="docs/assets/palette.svg" alt="Paleta de colores de La Colmena de la Vida" width="100%">
</p>

- **Tipografía UI:** `Segoe UI`, `Tahoma`, `Geneva`, `Verdana`, sans-serif.
- **Tipografía PDF:** `Times`, `Times New Roman`, serif (sobre membrete Carta en `assets/img/pagina.png`).
