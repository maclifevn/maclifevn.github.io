# MChat 1.2.4 (6)

## Tiếng Việt

1. MChat dùng ít bộ nhớ hơn khi bạn chuyển qua lại giữa các tài khoản: lúc bạn rời một tài khoản, MChat bỏ bản trang cũ mà trình duyệt giữ lại cho nút Lùi. Với một số trang như LinkedIn, bản trang cũ này chiếm tới vài trăm MB. Nút Lùi vẫn dùng được, chỉ là trang cũ được tải lại.
2. Khi máy thiếu bộ nhớ kéo dài (biểu đồ "Áp lực bộ nhớ" trong Activity Monitor ở mức vàng), MChat cho ngủ dần các tài khoản chạy nền: mỗi phút một tài khoản bạn chưa mở ít nhất 10 phút, tài khoản tốn bộ nhớ nhất trước, cho tới khi máy hết thiếu. Trước đây MChat chỉ cho ngủ một tài khoản lúc máy vừa báo thiếu. Ở mức đỏ, mọi tài khoản chạy nền thuộc diện này ngủ ngay, và "Kiểm tra tin mới lúc ngủ" tạm hoãn tới khi máy bớt thiếu bộ nhớ. Tài khoản đặt "Luôn thức", tài khoản đang xem, đang gọi hoặc đang tải file không bị cho ngủ; tài khoản nào cần nhận tin ngay thì đặt "Luôn thức".
3. Nhật ký chẩn đoán ghi thêm bộ nhớ của từng tài khoản và của cả app để hỗ trợ xử lý sự cố; không ghi thông tin định danh.

Yêu cầu: macOS 15 trở lên, máy Apple silicon hoặc Intel.

## English

1. MChat uses less memory when you switch between accounts: when you leave an account, MChat drops the old copy of the page that the browser engine keeps for the Back button. On some pages, such as LinkedIn, that copy can take several hundred MB. Back still works; the earlier page just loads again.
2. When your Mac stays low on memory (the "Memory Pressure" graph in Activity Monitor is yellow), MChat now puts background accounts to sleep one at a time: each minute, one account you haven't opened for at least 10 minutes, the one using the most memory first, until your Mac is no longer short of memory. Previously MChat put only one account to sleep when your Mac first reported low memory. When the graph turns red, every such background account sleeps right away, and "Check for new messages while asleep" waits until memory frees up. Accounts set to "Always awake", the account you're viewing, and accounts in a call or downloading a file are never put to sleep; set an account to "Always awake" if you need its messages instantly.
3. The diagnostic log now records memory use per account and for the whole app, to help with troubleshooting; no identifying information is recorded.

Requires macOS 15 or later, on Apple silicon or Intel.
