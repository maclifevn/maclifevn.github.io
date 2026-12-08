# MChat 1.2.8 (10)

## Tiếng Việt

1. Sửa lỗi: bộ gõ tiếng Việt như MKey, EVKey, OpenKey có thể ngừng gõ được trong MChat, ở mọi tài khoản, cho tới khi thoát app, trong khi trình duyệt vẫn gõ bình thường. Lỗi xảy ra sau khi một ô mật khẩu trong trang đang được chọn, như trang đăng nhập Zalo hay ô mã PIN khôi phục tin nhắn của Messenger, rồi bạn đóng hoặc thu nhỏ cửa sổ MChat. Khi đó chế độ nhập bảo mật (Secure Input) của macOS không được tắt, và chế độ này chặn mọi bộ gõ. Nay MChat tắt chế độ này ngay khi trang có ô mật khẩu rời cửa sổ.

Yêu cầu: macOS 15 trở lên, máy Apple silicon hoặc Intel.

## English

1. Fixes a bug where Vietnamese input methods such as MKey, EVKey and OpenKey could stop working in MChat, in every account, until you quit the app, while browsers kept working normally. It happened after a password field on a page was selected, such as the Zalo sign-in page or Messenger's PIN prompt for restoring messages, and you then closed or minimized the MChat window. macOS secure input mode, which blocks every input method, was left on. MChat now turns it off as soon as the page with the password field leaves the window.

Requires macOS 15 or later, on Apple silicon or Intel.
