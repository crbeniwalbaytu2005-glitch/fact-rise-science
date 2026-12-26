FACT RISE SCIENCE — शुरुआती ऑफलाइन-फ्रेंडली वेब ऐप

इस ZIP में:
- index.html: ऐप
- manifest.json: मोबाइल पर install/PWA metadata
- sw.js: पहली बार ऑनलाइन खोलने के बाद ऐप shell cache करने के लिए

Android फोन से चलाने का आसान तरीका:
1. ZIP को फोन में डाउनलोड करके Extract करें।
2. GitHub पर नया public repository बनाएं: fact-rise-science
3. Add file > Upload files में ZIP extract करके तीनों फाइलें अपलोड करें (ZIP नहीं, अंदर की फाइलें)।
4. Settings > Pages > Deploy from a branch > main > /(root) > Save चुनें।
5. कुछ मिनट बाद GitHub Pages का URL खोलें। Chrome के मेनू से Add to Home screen करें।
6. पहली बार URL ऑनलाइन खोलें; फिर एक बार reload करें। उसके बाद airplane mode में खोलकर जांचें।

महत्वपूर्ण:
- यह पहला MVP/prototype है, पूर्ण NCERT/NEET प्रश्न बैंक नहीं।
- अभी केवल 6 नमूना प्रश्न हैं (हर विषय/भाषा के लिए एक)।
- Admin में JSON Import से अपने प्रश्न जोड़े जा सकते हैं। प्रश्न इसी फोन/ब्राउज़र में localStorage में सेव होते हैं।
- दूसरे फोन पर प्रश्न अपने-आप sync नहीं होंगे। उसके लिए बाद में मुफ्त cloud database/authentication जोड़ना होगा।
- वास्तविक NCERT/NEET प्रश्न बैंक को सत्यापित स्रोतों से जोड़ना होगा; ऐप अभी कोई पूर्णता या आधिकारिक NCERT संबद्धता दावा नहीं करता।
- ऑफलाइन shell के लिए HTTPS hosting (जैसे GitHub Pages) और पहली ऑनलाइन लोडिंग जरूरी है।
