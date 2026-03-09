# GIS Quang Hưng – Garbage Collection

Hệ thống bản đồ thu gom rác khu vực Quang Hưng, chạy hoàn toàn bằng Docker.

## Công nghệ

- **PostgreSQL 16 + PostGIS 3.4** – Database không gian
- **GeoServer** – Publish dữ liệu qua WMS/WFS
- **Leaflet.js** – Hiển thị bản đồ trên web
- **Docker Compose** – Đóng gói toàn bộ

## Cấu trúc project

```
├── docker-compose.yml              # PostGIS container
├── docker-compose-geoserver.yml    # GeoServer container
├── Garbage.zip                     # Dữ liệu shapefile gốc
├── garbage_style.sld               # Style SLD (điểm rác đỏ)
├── index.html                      # Bản đồ web (Leaflet + WFS)
├── chi-tiet.md                     # Tài liệu chi tiết từng bước
└── README.md                       # File này
```

## Hướng dẫn sử dụng (lần sau mở lại)

### Bước 1 – Khởi động containers

```bash
docker compose up -d
docker compose -f docker-compose-geoserver.yml up -d
```

### Bước 2 – Kiểm tra

| Service | URL | Login |
|---|---|---|
| PostGIS | `localhost:5432` | postgres / duahau123 |
| GeoServer | `http://localhost:8080/geoserver/web/` | admin / yourgeopass |

### Bước 3 – Xem bản đồ

Chuột phải `index.html` → **Open with Live Server** → browser mở bản đồ tự động.

### Bước 4 – Tắt khi xong

```bash
docker compose down
docker compose -f docker-compose-geoserver.yml down
```

## Dữ liệu

| Table | Số record | Loại |
|---|---|---|
| garbage_quanghung | 11 | Điểm thu gom rác |
| road_quanghung | 110 | Đường |
| building_quanghung | 174 | Tòa nhà |
| bounds_quanghung | 1 | Ranh giới khu vực |
| instruction_generated_quanghung | 110 | Tuyến chỉ dẫn |

## Ghi chú

- Dữ liệu không cần import lại (đã lưu trong Docker volume `postgis-data`)
- GeoServer workspace/store/layers cũng đã lưu trong volume `geoserver-data`
- Chỉ cần `docker compose up -d` là mọi thứ hoạt động
- Xem [chi-tiet.md](chi-tiet.md) để biết từng lệnh đã chạy
