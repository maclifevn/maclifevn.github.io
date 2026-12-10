# MChat 1.2.15 (17)

## Tiếng Việt

1. Sửa lỗi: trên macOS 26, Messenger có thể quay vòng mãi mà không nạp được lịch sử trò chuyện, kèm theo trang chiếm nhiều RAM và gõ bị trễ. Nguyên nhân là phần tối ưu gõ tiếng Việt thêm vào ở bản 1.2.10 không hợp với macOS 26. Nay phần đó chỉ bật từ macOS 27; các bản macOS cũ hơn dùng lại cách cũ. Nếu bạn đã thêm dòng CSS riêng để chữa tạm thì có thể xoá.

Yêu cầu: macOS 15 trở lên, máy Apple silicon hoặc Intel.

## English

1. Fixes a bug on macOS 26 where Messenger could keep spinning without loading chat history, while the page used a lot of memory and typing lagged. The typing optimization added in 1.2.10 did not work well with macOS 26. It is now enabled only on macOS 27 and later; older macOS versions go back to the previous behavior. If you added a custom CSS line as a workaround, you can remove it.

Requires macOS 15 or later, on Apple silicon or Intel.
