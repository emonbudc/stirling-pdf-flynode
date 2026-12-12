FROM stirlingtools/stirling-pdf:3.3.0
USER root
RUN mkdir -p /usr/share/tesseract-ocr/5/tessdata /usr/share/tessdata \
 && (curl -fsSL -o /usr/share/tesseract-ocr/5/tessdata/ben.traineddata https://github.com/tesseract-ocr/tessdata/raw/main/ben.traineddata || wget -q -O /usr/share/tesseract-ocr/5/tessdata/ben.traineddata https://github.com/tesseract-ocr/tessdata/raw/main/ben.traineddata) \
 && cp /usr/share/tesseract-ocr/5/tessdata/ben.traineddata /usr/share/tessdata/ 2>/dev/null; ls -lh /usr/share/tesseract-ocr/5/tessdata/ben.traineddata
EXPOSE 8080
