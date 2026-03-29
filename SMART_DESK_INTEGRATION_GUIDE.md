/// HƯỚNG DẪN TÍCH HỢP SMART DESK SCREEN VỚI DATABASE
///
/// Smart Desk Screen trả về một Map với dữ liệu giao dịch:
/// {
///   'amount': double,         // Số tiền nhập vào
///   'category': String,       // ID danh mục (e.g., 'food', 'transport')
///   'categoryName': String,   // Tên danh mục (e.g., '🍔 Ăn uống')
///   'date': DateTime,         // Ngày giao dịch
/// }
///
/// BƯỚC 1: Cập nhật hàm _buildHeader() trong home_screen.dart
///
/// Thay đổi logic xử lý kết quả:
///
/// if (result != null) {
///   await Provider.of<TransactionProvider>(context, listen: false)
///       .addTransaction(
///         title: result['categoryName'],
///         amount: result['amount'],
///         category: result['category'],
///         date: result['date'],
///         isExpense: true, // Hoặc true tùy theo yêu cầu
///       );
///   ScaffoldMessenger.of(context).showSnackBar(
///     SnackBar(
///       content: Text(
///         'Đã thêm giao dịch: ${Formatting.formatCurrency(result['amount'])}',
///       ),
///       backgroundColor: Colors.green,
///     ),
///   );
/// }
///
/// BƯỚC 2: Kiểm tra phương thức addTransaction trong TransactionProvider
///
/// Hàm này phải:
/// - Nhận các tham số: title, amount, category, date, isExpense
/// - Tạo TransactionModel mới
/// - Lưu vào database (sqflite)
/// - Gọi notifyListeners() để cập nhật UI
///
/// BƯỚC 3: Thêm âm thanh và rung (Optional - GIAI ĐOẠN 4)
///
/// Để thêm âm thanh khi tạo giao dịch:
/// - Cài đặt package: audioplayers
/// - Tải file âm thanh (.mp3) vào thư mục assets/sounds/
/// - Gọi _playSound() trong smart_desk_screen.dart khi thả thành công
/// - Cập nhật hàm _playSound() để phát audio thực tế
///
/// Để thêm rung:
/// - Sử dụng HapticFeedback (đã có sẵn trong smart_desk_screen.dart)
/// - Đang gọi ở các điểm chính:
///   - _onMoneyAccepted(): mediumImpact
///   - _onCategoryAccepted(): lightImpact
///   - _saveTransaction(): heavyImpact
///   - _undo(): heavyImpact
///
/// BƯỚC 4: Thêm ảnh tờ tiền (Optional - GIAI ĐOẠN 4)
///
/// Để thay thế hình ảnh các tờ tiền:
/// 1. Tải ảnh tờ tiền Việt Nam (10k, 20k, 50k, 100k, 200k, 500k)
/// 2. Bỏ vào thư mục: assets/images/money/
/// 3. Cập nhật moneyDenominations list:
///    {'value': 10000, 'label': '10K', 'image': 'assets/images/money/10k.png', 'color': Color(...)}
/// 4. Cập nhật _buildDraggableMoneyCard() để hiển thị ảnh thay vì màu
///
/// BƯỚC 5: Kiểm tra và test
///
/// 1. Mở app
/// 2. Bấm nút Smart Desk (icon edit_note ở góc trên)
/// 3. Kéo thả một vài tờ tiền (ví dụ: 50k + 20k)
/// 4. Bấm vào số tiền để sửa
/// 5. Chọn danh mục
/// 6. Chọn ngày nếu cần
/// 7. Bấm nút "Xong"
/// 8. Kiểm tra xem giao dịch đã xuất hiện trên màn hình chính chưa
///
/// MẸO & TIP:
///
/// - Nếu muốn giao dịch là "Thu nhập" thay vì "Chi tiêu", đặt isExpense: false
/// - Có thể mở Smart Desk từ màn hình khác bằng cách:
///   Navigator.push(context, MaterialPageRoute(builder: (_) => SmartDeskScreen()))
/// - Để quay lại màn hình mà không lưu: bấm nút "Hủy" hoặc back button
/// - Lịch sử Undo (historyStack) chỉ lưu các lần nhập tiền, không lưu danh mục
///   nên nếu muốn undo danh mục, người dùng phải kéo lại danh mục khác
///
