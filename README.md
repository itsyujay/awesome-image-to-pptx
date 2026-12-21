# Awesome Image to PPTX [![Awesome](https://awesome.re/badge.svg)](https://awesome.re)

> Tools and open-source building blocks that turn slide images, screenshots and image-only PDFs into editable PowerPoint.

Each line says what the tool's own site or README states: what it does, its pricing model, and its output where the site names it. Nothing here is ranked or tested by this list. Entries were checked on 2026-12-21.

The maintainer also makes LayerUndo, which is listed under the same rules as everything else.

## Contents

- [Image and screenshot converters](#image-and-screenshot-converters)
- [PDF suites with OCR](#pdf-suites-with-ocr)
- [AI deck generators that accept images](#ai-deck-generators-that-accept-images)
- [Open-source converters](#open-source-converters)
- [PPTX libraries](#pptx-libraries)
- [OCR](#ocr)
- [Layout and table detection](#layout-and-table-detection)
- [Inpainting and segmentation](#inpainting-and-segmentation)
- [Chart data extraction](#chart-data-extraction)
- [PDF rendering](#pdf-rendering)
- [Datasets](#datasets)
- [Benchmarks](#benchmarks)

## Image and screenshot converters

Rebuild a slide image as a PPTX that keeps the original layout.

- [2pptx](https://2pptx.com/) - Converts NotebookLM and GPT Image slides, screenshots, image PDFs and image-only PPTX into PPTX with editable text on a rebuilt background; says chart data and animations are not restored. Freemium. Its basic modes are open source as [editable-ppt-2pptx](https://github.com/grayliu18/editable-ppt-2pptx).
- [AI Slide Editor](https://apps.apple.com/us/app/ai-slide-editor/id6761469500) - Apple app that rebuilds slide images on the device, replacing burned-in text with editable text layers; exports PPTX or PDF. Free with in-app purchases.
- [Codia AI NoteSlide](https://codia.ai/noteslide/image-to-ppt) - Converts images, screenshots, scans, PDFs and PPTX into PPTX with editable text, shapes and layout. Freemium, monthly plans.
- [CopySlides](https://copyslides.com/) - Converts images, NotebookLM PDFs and video frames into PPTX with editable text boxes, shapes and charts; also a Chrome extension. Free start, then monthly or one-time plans.
- [Edit in PPT](https://ppt.gptsci.com/) - Converts images, PDFs and NotebookLM decks into PPTX with text boxes, tables and charts with editable data; Android app Photo2PPT. Freemium, 5 free conversions a month.
- [EditablePPT](https://editableppt.com/) - Converts PNG, JPG, WebP, PDF and image-only PPTX into PPTX with native text boxes and separate image layers; says charts and tables may come back as pictures. Freemium, monthly plans or one-off page packs.
- [Image2PPT](https://image2ppt.com/) - Converts screenshots, PDF pages and AI slide images into PPTX with text, tables and lines as native objects. Pay per slide; 3 free credits for new users.
- [LayerUndo](https://layerundo.com/?utm_source=github&utm_medium=awesome&utm_campaign=list) - Converts slide images, screenshots and image-only PDFs into PPTX with native text boxes, shapes and separate images; MCP server and REST API. 5 free pages, then one-off credit packs.
- [MagicSlides Clone Slides](https://www.magicslides.app/tools/clone-slides) - Recreates a slide image as PPTX or Google Slides with boxes, columns and dividers as native shapes. Freemium, 1 free clone.
- [PDF OCR - Scan to Word/PPTX](https://apps.apple.com/us/app/pdf-ocr-scan-to-word-pptx/id6757434050) - iOS app that converts scans, photos and image PDFs into editable PPTX or DOCX on the device. Free with watermark; Pro removes it.
- [Reslide](https://reslide.tosea.ai/) - Converts PDFs and page images into PPTX with text boxes, vector shapes and separate pictures; web workspace and API. Freemium, 10 free pages. The same company offers a free [PNG to Editable PPT](https://tosea.ai/free-tools/png-to-editable-ppt) tool.

## PDF suites with OCR

General PDF converters whose PDF-to-PowerPoint route runs OCR on scanned pages.

- [ABBYY FineReader PDF](https://pdf.abbyy.com/finereader-pdf-for-mac/how-to/convert-pdfs/) - Desktop OCR suite for Windows and Mac that converts scanned PDFs into PPTX and other editable formats. Paid, free trial.
- [Adobe Acrobat](https://www.adobe.com/acrobat/how-to/pdf-to-powerpoint-pptx-converter.html) - Runs OCR automatically on scanned text when exporting a PDF to PowerPoint. Paid (Acrobat Pro), free trial.
- [Genspark PDF to PPT](https://www.genspark.ai/tools/pdf-to-ppt) - Reads scanned and image-only PDFs with AI vision and converts them into editable PowerPoint content. Free to try; plans not public without login.
- [iLovePDF](https://www.ilovepdf.com/pdf_to_powerpoint) - Online PDF to PowerPoint; OCR for scanned PDFs is a Premium option. Freemium.
- [Nitro PDF](https://www.gonitro.com/pdf-to-powerpoint) - PDF suite whose features include converting scanned PDFs with OCR; PDF to PowerPoint. Paid, 14-day free trial.
- [Online2PDF](https://online2pdf.com/pdf-to-powerpoint) - Online PDF to PowerPoint with an OCR option, up to 100 pages. Free.
- [Smallpdf](https://smallpdf.com/pdf-to-ppt) - Online PDF to PowerPoint; OCR is a Pro feature. Freemium.
- [UPDF](https://updf.com/online-pdf-tools/pdf-to-ppt/) - PDF editor whose built-in OCR converts scanned PDFs into editable PowerPoint. Freemium; OCR in the paid plan.
- [Wondershare PDFelement](https://pdf.wondershare.com/ocr/convert-image-to-editable-powerpoint.html) - Desktop PDF editor; runs OCR with "Editable Text" before converting to PPT. Free download, paid plans.

## AI deck generators that accept images

These read an image or scan and write new slides from its content; they do not keep the original layout.

- [Felo Image to PPT](https://felo.ai/slides/image-to-ppt) - Reads headings and text blocks from an image, proposes an outline, and exports editable PPTX. Monthly plans.
- [Gamma](https://gamma.app/explore/content/guides/convert-scanned-pdf-into-editable-slides) - Imports PDFs and PPTX, including scans, and reshapes the content into new slides; exports PPTX and Google Slides. Freemium.
- [Kimi PNG to PPT](https://www.kimi.com/capabilities/png-to-ppt) - Extracts text, layout elements and graphics from images and generates slides. Pricing not stated on the page.

## Open-source converters

- [banana-slides](https://github.com/Anionex/banana-slides) - AI slide generator (from ideas, outlines, documents or images) that exports image slides as editable PPTX, including a text-only editable mode. AGPL-3.0.
- [GordenSuperPPTSkills](https://github.com/GordenSun/GordenSuperPPTSkills) - Agent skills that generate image slides and convert slide images to PPTX in four layers (background, structure, icons, text). Source available; no licence stated.
- [image-to-editable-ppt-skill](https://github.com/ningzimu/image-to-editable-ppt-skill) - Codex agent skill that converts slide images, PDFs and image-based PPTX into PPTX with native text boxes, shapes and tables. MIT.
- [image2pptx](https://github.com/Daniel-Siae/image2pptx) - Local tool that turns PaddleOCR-VL layout JSON plus the source image into PPTX with text boxes, native tables where possible, and cropped pictures. MIT.
- [NBLM2PPTX](https://github.com/laihenyi/NBLM2PPTX) - Offline desktop app (macOS, Windows) for NotebookLM-style slide images: on-device OCR and LaMa inpainting, output with separated backgrounds, editable shapes, tables and text. MIT.
- [px-image2pptx](https://github.com/JadeLiu-tech/px-image2pptx) - Python pipeline: PaddleOCR finds the text, LaMa inpaints it out of the background, python-pptx adds editable text boxes on top. MIT.

## PPTX libraries

- [Apache POI](https://poi.apache.org/components/slideshow/) - Java API for Microsoft Office formats; XSLF reads and writes PPTX. Apache-2.0.
- [Open XML SDK](https://github.com/dotnet/Open-XML-SDK) - Microsoft's .NET library for reading and writing Office Open XML files, including PPTX. MIT.
- [PptxGenJS](https://github.com/gitbrent/PptxGenJS) - JavaScript library that creates PPTX with text, tables, shapes, images and charts, in Node, React or the browser. MIT.
- [pptx-automizer](https://github.com/singerla/pptx-automizer) - Node.js library that builds PPTX from existing template slides. MIT.
- [python-pptx](https://github.com/scanny/python-pptx) - Python library that creates, reads and updates PPTX, including text boxes, auto shapes, tables and column, bar, line and pie charts. MIT.
- [ShapeCrawler](https://github.com/ShapeCrawler/ShapeCrawler) - .NET library for reading, modifying and generating PPTX without Office installed. MIT.

## OCR

- [docTR](https://github.com/mindee/doctr) - Text detection and recognition library for PyTorch. Apache-2.0.
- [EasyOCR](https://github.com/JaidedAI/EasyOCR) - Python OCR with 80+ languages. Apache-2.0.
- [OCRmyPDF](https://github.com/ocrmypdf/OCRmyPDF) - Adds a searchable OCR text layer to scanned PDFs (Tesseract-based). MPL-2.0.
- [PaddleOCR](https://github.com/PaddlePaddle/PaddleOCR) - OCR and document parsing toolkit, including PP-OCR, PP-Structure and PaddleOCR-VL. Apache-2.0.
- [RapidOCR](https://github.com/RapidAI/RapidOCR) - PaddleOCR models packaged for ONNX Runtime, OpenVINO and other runtimes, for several languages. Apache-2.0.
- [Surya](https://github.com/datalab-to/surya) - OCR, layout analysis, reading order and table recognition in 90+ languages. Code Apache-2.0, models OpenRAIL-M.
- [Tesseract](https://github.com/tesseract-ocr/tesseract) - Long-standing open-source OCR engine with LSTM recognition and many language packs. Apache-2.0.

### Vision-language OCR models

- [DeepSeek-OCR](https://github.com/deepseek-ai/DeepSeek-OCR) - Vision-language model for document OCR that compresses page images into few tokens. MIT.
- [dots.ocr](https://github.com/studio-dots-ai/dots.ocr) - Single vision-language model for multilingual layout detection and content recognition. MIT.
- [olmOCR](https://github.com/allenai/olmocr) - Toolkit that converts PDF, PNG and JPEG documents into clean Markdown with a vision-language model. Apache-2.0.

## Layout and table detection

- [Docling](https://github.com/docling-project/docling) - Parses PDFs, images and Office files into a structured document with layout, reading order, tables and chart data. MIT.
- [DocLayout-YOLO](https://github.com/opendatalab/DocLayout-YOLO) - YOLO-based document layout detection model. AGPL-3.0.
- [MinerU](https://github.com/opendatalab/MinerU) - Converts PDFs and images into Markdown/JSON with layout, tables and formulas. Apache-2.0 with additional terms.
- [RapidLayout](https://github.com/RapidAI/RapidLayout) - Layout analysis for Chinese and English documents on ONNX Runtime. Apache-2.0.
- [RapidTable](https://github.com/RapidAI/RapidTable) - Table structure recognition inference library. Apache-2.0.

## Inpainting and segmentation

- [LaMa](https://github.com/advimman/lama) - Large-mask image inpainting; commonly used to remove text from a slide background. Apache-2.0.
- [OpenCV inpainting](https://docs.opencv.org/4.x/df/d3d/tutorial_py_inpainting.html) - Classical `cv2.inpaint` (Telea and Navier-Stokes) for small masks. Apache-2.0.
- [rembg](https://github.com/danielgatis/rembg) - Removes image backgrounds, for cutting pictures and icons out as separate objects. MIT.
- [SAM 2](https://github.com/facebookresearch/sam2) - Promptable segmentation model for images and video. Apache-2.0.

## Chart data extraction

- [DePlot](https://github.com/google-research/google-research/tree/master/deplot) - Model that translates a chart image into its underlying data table. Apache-2.0.
- [UniChart](https://github.com/vis-nlp/UniChart) - Pretrained chart model whose tasks include generating a chart's data table. MIT.
- [WebPlotDigitizer](https://github.com/automeris-io/WebPlotDigitizer) - Semi-automatic tool for extracting numeric data from plot images. AGPL-3.0.

## PDF rendering

- [pdf2image](https://github.com/Belval/pdf2image) - Python wrapper around Poppler's `pdftoppm` that turns PDF pages into images. MIT.
- [PyMuPDF](https://github.com/pymupdf/PyMuPDF) - Python bindings for MuPDF: render pages, extract text and images. AGPL-3.0, commercial licence available.

## Datasets

- [ChartQA](https://github.com/vis-nlp/ChartQA) - Question answering over real-world chart images, with annotations. GPL-3.0.
- [DocLayNet](https://github.com/DS4SD/DocLayNet) - 80,863 human-annotated document pages with 11 layout classes. CDLA-Permissive-1.0.
- [PlotQA](https://github.com/NiteshMethani/PlotQA) - 224k scientific plots (bar, line, dot-line) built from real-world data, with 28.9M question-answer pairs. MIT.
- [PubLayNet](https://github.com/ibm-aur-nlp/PubLayNet) - Large document layout dataset generated from PubMed Central articles. CDLA-Permissive annotations.
- [PubTabNet](https://github.com/ibm-aur-nlp/PubTabNet) - 568k table images annotated with their HTML structure. CDLA-Permissive annotations.
- [SlideVQA](https://github.com/nttmdlab-nlp/SlideVQA) - Slide-deck images with multi-slide questions, OCR text and bounding boxes. Evaluation-only licence.

## Benchmarks

- [CharXiv](https://github.com/princeton-nlp/CharXiv) - Chart understanding benchmark built from real charts in arXiv papers. Apache-2.0.
- [OmniDocBench](https://github.com/opendatalab/OmniDocBench) - Benchmark for document parsing: text, layout, tables, formulas and reading order. Apache-2.0.
- [image-to-pptx-bench](https://github.com/itsyujay/image-to-pptx-bench) - 61 openly licensed slide images and scans with ground-truth text, scoring scripts and results for image-to-PPTX converters. Made by LayerUndo, which is one of the tools tested. MIT and CC-BY-4.0.

## Contributing

See [contributing.md](contributing.md) to add or fix an entry.
