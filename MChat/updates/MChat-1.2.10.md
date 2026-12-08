# MChat 1.2.10 (12)

## Tiếng Việt

1. Sửa lỗi: gõ chữ ở Messenger, nhất là gõ tiếng Việt, chậm hơn hẳn so với gõ trong trình duyệt. Mỗi phím gõ làm trang Facebook tính lại bố cục của cả trang, gồm danh sách tin nhắn và danh sách cuộc trò chuyện, mà bộ gõ tiếng Việt sửa hai lần cho mỗi chữ có dấu. Nay MChat giới hạn việc tính lại trong khung cuộc trò chuyện, và tạm hoãn việc theo dõi danh sách cuộc trò chuyện trong lúc bạn đang gõ.
2. Sửa lỗi: trên Gmail, mở xem file Word đính kèm thì từ trang thứ hai trở đi báo "There was a problem loading this page". Máy chủ của Google gửi dữ liệu các trang nén hai lớp, và tầng mạng của macOS không giải nén lớp nào. Nay MChat giải nén nốt, nên xem được cả file.

Yêu cầu: macOS 15 trở lên, máy Apple silicon hoặc Intel.

## English

1. Fixes slow typing in Messenger, especially in Vietnamese, compared with typing in a browser. Each keystroke made the Facebook page recompute the layout of the whole page, including the message list and the chat list, and Vietnamese input methods edit twice for every accented letter. MChat now keeps that work inside the conversation pane, and pauses watching the chat list while you type.
2. Fixes a bug where opening a Word attachment in Gmail showed "There was a problem loading this page" from the second page on. Google's server sends the page data compressed twice, and macOS networking does not decompress either layer. MChat now finishes the decompression, so the whole file shows.

Requires macOS 15 or later, on Apple silicon or Intel.
