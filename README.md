# 멀티모달 AI와 영상 검색 RAG

이미지·텍스트를 함께 처리하는 모델을 비교하고, 영상 프레임 검색과 문서 OCR에 적용한 Jupyter 실습입니다.

## 대표 실습

- [ViT](02_vision_transformer/01_vision_transformer.ipynb)는 이미지를 패치 토큰으로 표현합니다. [CLIP](03_clip_blip/01_clip.ipynb)은 이미지와 텍스트를 같은 임베딩 공간에서 비교하고, [BLIP](03_clip_blip/)은 이미지 설명과 시각 질의응답을 생성합니다.
- [영상 검색 RAG](04_multimodal_rag/)는 OpenCV로 프레임을 추출하고, OpenAI 모델로 프레임 설명을 만든 뒤 Chroma에 벡터를 저장합니다. 검색된 프레임을 답변 근거로 표시합니다.
- [PDF OCR](06_document_ocr/01_pdf_ocr.ipynb)은 PyMuPDF로 PDF 페이지를 처리하고 PaddleOCR로 스캔 문서의 텍스트를 추출합니다.

## 실행

영상 실습은 [프레임 추출](04_multimodal_rag/03_video_frame_extraction.ipynb)부터 [검색 및 답변](04_multimodal_rag/06_video_searching_rag.ipynb)까지 번호 순으로 실행합니다. 노트북별 모델과 패키지 설정을 확인하며, OpenAI 호출 단계에는 `OPENAI_API_KEY`가 필요합니다.
