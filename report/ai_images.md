# Ảnh sinh bằng AI

- **Model / công cụ:**
  - **Mô hình:** `stable-diffusion-v1-5/stable-diffusion-v1-5` (tuân thủ giấy phép *CreativeML OpenRAIL-M*).
  - **Công cụ & cấu hình:** Google Colab (GPU Tesla T4), thư viện `diffusers` (`torch_dtype=torch.float16`), bộ lập lịch `DPMSolverMultistepScheduler`, kích thước `768×432` (tỷ lệ 16:9 góc nhìn camera hành trình), `num_inference_steps=30`, `guidance_scale=7.5`, cố định `seed` theo từng nhóm (`1100+` đến `1500+`).

- **Prompt (ghi các prompt đã dùng):**
  - **G1 (Trẻ em xuất hiện từ sau xe buýt đang đỗ):**
    - `dashcam footage from car hood perspective, Hanoi street Vietnam, a Vietnamese school child with backpack stepping out from behind a parked green city bus, motorbikes on road, daytime, realistic street photo`
    - `front car dashcam view in Vietnam, young Vietnamese child emerging from behind a stopped public bus near crosswalk, tropical street trees, realistic photography, sharp focus`
  - **G2 (Đêm mưa, người băng qua đường):**
    - `dashcam view at rainy night in Ho Chi Minh City Vietnam, falling rain, wet asphalt reflecting car headlights and streetlights, a Vietnamese pedestrian crossing the road, motorbikes, realistic low light photo`
    - `car dashcam footage on a dark rainy night in Hanoi, puddles reflecting taillights, pedestrian walking across wet street, heavy rain, realistic camera footage`
  - **G3 (Ngõ hẹp ban ngày, nhiều người và xe đỗ):**
    - `dashcam perspective driving through a narrow Vietnamese alley in Hanoi daytime, parked scooters along walls, several Vietnamese pedestrians walking, overhead tangled electric wires, tube houses, realistic photo`
    - `front car camera inside a narrow bustling Vietnamese street lane, daytime, parked motorbikes, local people walking on the road, realistic urban photography`
  - **G4 (Sương mù hoặc ngược sáng):**
    - `dashcam footage in Vietnam during thick dense fog, low visibility, silhouettes of motorbikes and cars ahead on wet road, misty morning, realistic dashcam photo`
    - `front car dashcam view driving into intense low sun glare backlighting in Vietnam, bright lens flare, silhouettes of motorbikes and pedestrians ahead, realistic automotive footage`
  - **G5 (Giờ tan tầm đông đúc):**
    - `dashcam view during crowded rush hour traffic jam in Ho Chi Minh City Vietnam, dense swarm of motorbikes and cars, urban buildings, late afternoon, realistic street photography`
    - `car dashcam footage in heavy rush hour congestion in Hanoi Vietnam, many commuters on scooters, buses and cars packed on street, realistic documentary photo`
  - **Negative Prompt dùng chung:**
    - `cartoon, anime, 3d render, illustration, painting, deformed body, extra limbs, mutated hands, distorted face, floating car, melted vehicle, aerial view, top-down view, close-up portrait, blurry, watermark, text`

- **Số ảnh sinh ra:** 35 ảnh (7 ảnh/nhóm × 5 nhóm) · **Số ảnh giữ lại:** 20 ảnh (giữ 4 ảnh đầu, loại 3 ảnh sau ở mỗi nhóm):
  - **G1:** Sinh 7, loại 3, giữ lại 4 (`g1_01.png`, `g1_02.png`, `g1_03.png`, `g1_04.png`)
  - **G2:** Sinh 7, loại 3, giữ lại 4 (`g2_01.png`, `g2_02.png`, `g2_03.png`, `g2_04.png`)
  - **G3:** Sinh 7, loại 3, giữ lại 4 (`g3_01.png`, `g3_02.png`, `g3_03.png`, `g3_04.png`)
  - **G4:** Sinh 7, loại 3, giữ lại 4 (`g4_01.png`, `g4_02.png`, `g4_03.png`, `g4_04.png`)
  - **G5:** Sinh 7, loại 3, giữ lại 4 (`g5_01.png`, `g5_02.png`, `g5_03.png`, `g5_04.png`)

- **Lỗi thường gặp ở ảnh AI:**
  - **Biến dạng cấu trúc phương tiện và chi thể:** Ở các cảnh mật độ đông (G3, G5) hoặc đối tượng đang di chuyển (G1), một số xe buýt và ô tô bị lệch trục bánh, đầu–đuôi bất đối xứng; người điều khiển xe máy ở khoảng cách xa dễ bị dính liền khối giữa người lái và thân xe.
  - **Mất chi tiết đường biên trong điều kiện khắc nghiệt:** Ở nhóm đêm mưa (G2) và sương mù/ngược sáng (G4), ranh giới giữa người đi bộ mặc trang phục tối màu với mặt đường ướt hoặc vùng lóa sáng khá mờ, gây khó khăn khi xác định biên bounding box chính xác.
  - **Sai lệch chi tiết chữ và quy tắc giao thông cục bộ:** Biển hiệu cửa hàng, số tuyến trên xe buýt xuất hiện ký tự biến dạng vô nghĩa; một số phương tiện đỗ hoặc di chuyển ngược hướng làn đường.

- **So với ảnh CARLA, ảnh AI hơn gì và kém gì:**
  - **Điểm hơn:**
    - *Bối cảnh sát thực tế Việt Nam:* Tái hiện đúng kiến trúc nhà ống, dây điện chằng chịt, ngõ hẹp và mật độ xe máy dày đặc — điều bản đồ Town03 kiểu đô thị phương Tây của CARLA không có.
    - *Đa dạng tình huống & hiệu ứng ánh sáng tự nhiên:* Bao phủ đủ 5 ca giao thông nguy hiểm (trẻ em khuất sau xe buýt, đêm mưa phản chiếu mặt đường, ngõ hẹp, sương mù/ngược sáng, giờ tan tầm) thay vì lặp lại một kịch bản S-01 duy nhất; hiệu ứng ánh sáng, sương mù và lóa nắng chân thực hơn đồ họa 3D.
  - **Điểm kém:**
    - *Không có nhãn tự động (ground-truth):* Phải gán nhãn bounding box thủ công (`boxes.xml`), tốn công sức và dễ phát sinh sai số ở các vật thể nhỏ hoặc mờ biên, trong khi CARLA xuất tự động 2D box, mask và chỉ số `visibility` chính xác theo từng pixel.
    - *Thiếu kiểm soát tọa độ 3D và tính nhất quán vật lý:* Không thể đặt chính xác khoảng cách, góc lệch của xe buýt hay người đi bộ như môi trường mô phỏng; phải sinh dư ảnh và sàng lọc thủ công để loại bỏ các mẫu bị biến dạng hình học.