# TravelBuddy - Trợ lý Du lịch Thông minh

Agent tư vấn du lịch Việt Nam sử dụng LangGraph + OpenAI, có khả năng tìm chuyến bay, tìm khách sạn và tính toán ngân sách tự động.

## Yêu cầu

- Python 3.9+
- OpenAI API Key

## Cài đặt

**1. Cài dependencies:**
```bash
pip install -r requirements.txt
```

**2. Tạo file `.env` ở thư mục gốc và thêm API key:**
```
OPENAI_API_KEY=your_openai_api_key_here
```

## Chạy agent

```bash
python agent.py
```

## Cách dùng

Sau khi chạy, nhập yêu cầu du lịch vào terminal. Ví dụ:

```
Bạn: Tôi ở Hà Nội, muốn đi Đà Nẵng 3 đêm, budget 10 triệu. Tư vấn giúp tôi
Bạn: Tìm chuyến bay từ Hồ Chí Minh đến Phú Quốc rẻ nhất
Bạn: Khách sạn ở Đà Nẵng dưới 1 triệu một đêm có gì?
```

Gõ `quit` hoặc `exit` để thoát.

## Cấu trúc project

```
├── agent.py          # LangGraph agent chính
├── tools.py          # 3 tools: search_flights, search_hotels, calculate_budget
├── system_prompt.txt # System prompt hướng dẫn hành vi agent
└── requirements.txt  # Dependencies
```
