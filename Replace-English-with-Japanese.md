```python
#coding: utf-8
import os
import json
import base64
import contextlib
import argparse
import datetime
from io import BytesIO
from tqdm import tqdm
from reportlab.lib.styles import ParagraphStyle
from reportlab.lib.colors import HexColor
from reportlab.platypus import BaseDocTemplate, PageTemplate, Paragraph, PageBreak, FrameBreak
from reportlab.platypus.frames import Frame
from reportlab.platypus.flowables import Spacer
from reportlab.pdfgen import canvas
from reportlab.pdfbase import pdfmetrics
from reportlab.pdfbase.ttfonts import TTFont
from gummy import journals, translators

fontname = "IPAEXM"
pdfmetrics.registerFont(TTFont(fontname, "/Library/Fonts/ipaexm.ttf"))

def autoscale_text(page, text, max_height, max_width, max_fontsize=10, max_leading=10, **kwargs):
    """Calculate font size and text placement given some base values

    Args:
        page ()
        text (str)             : A string of stuff to go into the paragraph.
        max_fontsize (int)     : Maximum Font Size.
        max_leading (int)      : Maximum Leading.
        max_height (int)       : Maximum Height.
        max_width (int)        : Maximum Width.
        style (ParagraphStyle) : A style definition as in reportlab.lib.styles.
    """
    width  = max_width+1
    height = max_height+1
    style  = ParagraphStyle(
        name="InAutoScaleFunc", fontName=fontname, 
        fontsize=max_fontsize+1, leading=max_leading+1, 
        firstLineIndent=0, **kwargs
    )
    paragraph = Paragraph(text=text, style=style)
    while (width>max_width) or (height>max_height):
        style.fontsize -= 1
        style.leading  -= 1
        paragraph = Paragraph(text=text, style=style)
        width, height = paragraph.wrapOn(page, max_width, max_height)

    return (style.fontsize, style.leading)

if __name__ == "__main__":
    parser = argparse.ArgumentParser(prog="replace-english-with-japanese", add_help=True)
    parser.add_argument("path", type=str, help="Path or URL to target PDF.")
    args = parser.parse_args()

    crawler = journals.get("pdf")
    translator = translators.get("deepl")
    pdf_pages = crawler.get_pdf_source(url=args.path)
    out_pdf_path = datetime.datetime.now(tz=None).strftime(f"output/%Y-%m-%d@%H.%M.%S.pdf")
    page = canvas.Canvas(out_pdf_path, pagesize=(595.35, 790.866))
    for (en, (x0,y0,x1,y1)) in tqdm(pdf_pages):
        try:
            width, height = (x1-x0, y1-y0)
            ja = translator.translate(query=en, correspond=False)
            fontsize, leading = autoscale_text(
                page=page, text=ja,
                max_height=height, max_width=width,
            )
            style  = ParagraphStyle(
                name="InAutoScaleFunc", fontName=fontname, 
                fontsize=fontsize, leading=leading,
                firstLineIndent=0,
            )
            paragraph = Paragraph(text=f"<font size={style.fontsize}>{ja}</font>", style=style)
            paragraph.wrapOn(page, width, height)
            paragraph.drawOn(canvas=page, x=x0, y=y0)
            page.showPage()
        except Exception as e:
            print(e)
    page.save()
    print(f"{out_pdf_path} is created.")

```