* Sử dụng workflow: “Trunk-based Development“ - team sẽ sử dụng 3 nhánh chính, bao gồm: master(main), feature, hotfix
![image](https://user-images.githubusercontent.com/16187686/191167027-d31c029f-6c70-4c05-902b-67507a8051bb.png)
* Mô tả: 
<html>
<body>
<!--StartFragment--><br class="Apple-interchange-newline">

Nhánh | Mô tả | Quy tắc
-- | -- | --
master(main) | Là nhánh chính, chứa source code các feature, hotfix đã hoàn thiện thông qua pull request, bao gồm cả việc review code, unit test, intergration test. | Phải luôn luôn có pull request khi muốn merge source code từ nhánh khác vào nhánh chính.
feature | Là nhánh dùng cho việc phát triển các tính năng mới, sau khi hoàn thành coding các tính năng → developer sẽ tạo pull request yêu cầu được merge vào nhánh master(main) để demo, phát hành. | Được rẽ nhánh từ nhánh master(main)Tên nhánh: feature/<id_feature>-implement-… → <id_feature> là mã của epic hoặc user story Jira.
hotfix | Là nhánh dùng để fix bug phát sinh sau khi approved 1 pull request hoặc khi phát hành. Sau khi hoàn thành coding → developer cũng sẽ tạo pull request yêu cầu merge vào nhánh master(main) để test và phát hành bản vá lỗi. | Được rẽ nhánh từ nhánh master(main)Tên nhánh: hotfix/<id_hotfix>-fix-… → <id_hotfix> là mã của issue hotfix trên Jira.

<br class="Apple-interchange-newline"><!--EndFragment-->
</body>
</html>
* Code Review bào gồm có 3 conditions:
1. Scan code styling (devops) TBD
2. CI  Build and Run test (devops) TBD
3. Người review cần phải follow checklist 
* Developer 
1. Khi create pr cần phải tuân thủ quy tắc trên.
2. Sau khi reviewer approve pr developer sẽ merge code vào master và delete nhánh hiện tại.
3. Theo dõi CI/CD cho đến khi được deploy lên dev môi trường sau đó test lại và chuyển status ticket.