# LifeOwner
MyLife
<!DOCTYPE html>
<body>


<header>
<h1>Lớp học – Một thời thanh xuân</h1>
<p>Nơi chúng ta gặp nhau, lớn lên và mang theo những ký ức không thể quên</p>
</header>


<!-- PHẦN 1 -->
<section>
<h2>1. Ý nghĩa và kỷ niệm</h2>
<p class="memory">
Lớp học không chỉ là nơi tiếp thu kiến thức, mà còn là mái nhà thứ hai của mỗi chúng ta.
Ở đó có những con người vui vẻ, chân thành và tốt đẹp. Những buổi học đầy tiếng cười,
những giờ ra chơi ồn ào, những lần cùng nhau cố gắng cho một bài kiểm tra hay một hoạt động tập thể.
Tất cả đã tạo nên một quãng thời gian thanh xuân rực rỡ – giản dị nhưng vô cùng đáng nhớ.
</p>
</section>


<!-- PHẦN 2 -->
<section>
<h2>2. Thành viên của lớp</h2>
<div class="members">


<div class="card" onclick="toggleDetails(this)">
<h3>Nguyễn Văn A</h3>
<p>(Bấm để xem thêm)</p>
<div class="details">
<p><strong>Lai lịch:</strong> Học sinh năng động, luôn có mặt trong các hoạt động của lớp.</p>
<p><strong>Tính cách:</strong> Vui vẻ, hòa đồng, hay giúp đỡ bạn bè.</p>
</div>
</div>


<div class="card" onclick="toggleDetails(this)">
<h3>Trần Thị B</h3>
<p>(Bấm để xem thêm)</p>
<div class="details">
<p><strong>Lai lịch:</strong> Học sinh chăm chỉ, học tập nghiêm túc.</p>
<p><strong>Tính cách:</strong> Nhẹ nhàng, tinh tế, luôn quan tâm đến mọi người.</p>
</div>
</div>


<div class="card" onclick="toggleDetails(this)">
<h3>Lê Văn C</h3>
<p>(Bấm để xem thêm)</p>
<div class="details">
<p><strong>Lai lịch:</strong> Cây hài của lớp, mang lại tiếng cười mỗi ngày.</p>
<p><strong>Tính cách:</strong> Hóm hỉnh, sáng tạo, lạc quan.</p>
</div>
</div>


</div>
</section>


<!-- PHẦN 3 -->
<section>
<h2>3. Ý nghĩa của tập thể lớp</h2>
<p class="final">
Một lớp học tốt đẹp không chỉ đến từ thành tích, mà đến từ những con người ở trong đó.
Có bạn bè luôn đồng hành, có cô giáo tận tâm dẫn dắt, lớp học trở thành nơi nuôi dưỡng ước mơ,
dạy chúng ta cách trưởng thành, yêu thương và sẻ chia. Dù sau này mỗi người một con đường,
ký ức về lớp học ấy vẫn sẽ mãi là một phần đẹp đẽ trong cuộc đời.
</p>
</section>


<footer>
<p>© 2026 | Trang web kỷ niệm lớp học – Made with ❤</p>
</footer>


<script>
function toggleDetails(card) {
const details = card.querySelector('.details');
details.style.display = details.style.display === 'block' ? 'none' : 'block';
}
</script>


</body>
</html>
