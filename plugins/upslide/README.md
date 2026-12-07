# UpSlide for Claude

Use UpSlide from Claude in PowerPoint and Excel. This plugin brings together the **UpSlide connector**
and the **UpSlide skills**, so Claude can act on your deck and workbook with UpSlide: insert content
from your UpSlide libraries, add logos, build sections and agendas, and create or update Excel links.

## What it contains

- **The UpSlide connector**: the UpSlide MCP server at `https://api.upslide.com/mcp`. You sign in with
  your own UpSlide account.
- **Seven skills**, each available as a slash command:
  - `/insert-slide`: insert a slide, shape, image or chart from the UpSlide Library.
  - `/insert-logos`: insert one or more company logos into the slide.
  - `/table-of-content`: add sections, subsections or an agenda slide, and refresh them.
  - `/create-excel-links`: send a chart, range or table from Excel to PowerPoint as an UpSlide link.
  - `/update-excel-links`: refresh UpSlide Excel links on a shape, slides or the whole deck.
  - `/read-link-metadata`: show the source file, sheet, author and last update of UpSlide links.
  - `/go-to-source`: open the Excel source of an UpSlide link.

## Requirements

- A paid Claude plan.
- Claude for PowerPoint and Claude for Excel (Claude for Microsoft 365).
- The UpSlide add-in installed, and an UpSlide account with access to the UpSlide connector.

## Get started

1. Install the **upslide** plugin.
2. Open **Customize > Connectors**, select **UpSlide**, click **Connect** and sign in with your
   UpSlide account.
3. Open a deck in Claude for PowerPoint, or a workbook in Claude for Excel, and type `/` to see the
   UpSlide skills.

## Data

The skills send your requests, and the content needed to carry them out, only to the UpSlide connector
(`https://api.upslide.com/mcp`), which acts through the UpSlide add-in on your machine.

One exception: to find a company's logo, `/insert-logos` may ask Claude to search the web for the
company's website domain (for example `airbus.com`). That search uses Claude's own web search; it
sends only the company name. The plugin does not call any other service.

## Support

See [upslide.com](https://www.upslide.com) or contact UpSlide support.
