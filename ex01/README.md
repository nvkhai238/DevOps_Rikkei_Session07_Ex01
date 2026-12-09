# Bài 1: Sửa lỗi cấu hình GitHub Actions cơ bản (cart-service)

Repo: https://github.com/nvkhai238/DevOps_Rikkei_Session07_Ex01
Tab Actions: https://github.com/nvkhai238/DevOps_Rikkei_Session07_Ex01/actions

## Cấu trúc

```
.github/workflows/ci.yml     # workflow (GitHub chỉ đọc workflow ở gốc repo)
ex01/cart-service/           # Spring Boot 4.2, Gradle wrapper, Java 17
ex01/README.md, run-output.txt, *.png
```

Vì code nằm trong `ex01/cart-service` nên workflow phải đặt ở `.github/workflows/` tại gốc repo.

## Quy trình debug: hiện tượng, giả thuyết, kiểm chứng, sửa

Lần push đầu tiên dùng nguyên văn file `ci.yml` của đề.

| Run | Hiện tượng (log) | Nguyên nhân gốc | Cách sửa |
|-----|------------------|-----------------|----------|
| #1 | `Invalid workflow file ... (Line: 4, Col: 9): Unexpected value '', (Line: 5, Col: 12): Unexpected value 'ubuntu-latest', (Line: 7, Col: 3): A sequence was not expected` | `runs-on` và `steps` thụt lề ngang hàng với `build`. YAML hiểu chúng là job tên `runs-on` và job tên `steps`, còn job `build` có giá trị rỗng. | Thụt `runs-on` và `steps` vào trong `build`, các bước `- uses`/`- name` thụt vào trong `steps`. |
| #2 | `./gradlew: No such file or directory`, exit code 127 | Lệnh chạy ở thư mục gốc repo, nhưng `gradlew` nằm ở `ex01/cart-service`. | Thêm `defaults.run.working-directory: ex01/cart-service`. |
| #3 | Thành công | `git commit -a` ở bước trước đã vô tình commit lại quyền thực thi của `gradlew` (100644 => 100755). Lỗi quyền chưa được kiểm chứng. | Xem run #4. |
| #4 | `./gradlew: Permission denied`, exit code 126 | Tôi cố ý commit `gradlew` ở mode 100644, giống khi commit từ Windows hoặc từ file zip. `actions/checkout` giữ đúng mode trong git, nên trên runner Linux file không có quyền thực thi. | Thêm `chmod +x ./gradlew` trước `./gradlew bootJar`. |
| #5 | `BUILD SUCCESSFUL`, tạo ra `cart-service-0.0.1-SNAPSHOT.jar` | | Pipeline xanh. |

Cách đọc mã thoát:
- 127: shell không tìm thấy lệnh hoặc file, tức là sai đường dẫn.
- 126: file có tồn tại nhưng không được phép thực thi, tức là thiếu quyền `x`.

Run #1 hiện 0s và không có job nào. Đây là dấu hiệu lỗi cú pháp workflow: GitHub dừng ngay khi parse, trước khi cấp runner.

Có hai cách sửa lỗi quyền:
- Trong workflow: `chmod +x ./gradlew`, cách đang dùng. Cách này chạy được bất kể file được commit từ máy nào.
- Trong git: `git update-index --chmod=+x gradlew` rồi commit. Cách này sửa tận gốc trong repo. Nên làm cả hai.

## File ci.yml cuối cùng

```yaml
name: Cart Service CI
on: [push]
jobs:
  build:
    runs-on: ubuntu-latest
    defaults:
      run:
        working-directory: ex01/cart-service
    steps:
      - uses: actions/checkout@v4
      - name: Setup Java
        uses: actions/setup-java@v4
        with:
          java-version: 17
          distribution: temurin
      - name: Build with Gradle
        run: |
          chmod +x ./gradlew
          ./gradlew bootJar
      - name: Show built jar
        run: ls -l build/libs
```

## Kiểm chứng trong lab Ubuntu 24.04

Trong container lab, tôi copy project với `gradlew` ở mode 644 rồi chạy:
- `./gradlew bootJar` báo `Permission denied` (exit 126), giống hệt trên runner.
- Sau `chmod +x`, build thành công và tạo ra file jar.

## Bằng chứng

- `run1_invalid_workflow.png`: trang run #1 với annotation `Invalid workflow file`.
- `run_logs.png`: log lỗi của run #2 (127) và run #4 (126), cùng log thành công của run #5. Lấy bằng `gh run view --log-failed`, vì trang web yêu cầu đăng nhập mới xem được log.
- `actions_runs.png`: tab Actions với 5 run. Các run fail trước, run cuối cùng xanh.
- `lab_gradlew_permission.png`: tái hiện lỗi và cách sửa trong lab.
- `run-output.txt`: toàn bộ output ở dạng text.

Đề không đặt tên cho ảnh, nên tôi tự đặt tên như trên.

Lưu ý: commit đầu tiên có message là tên repo. Các commit sau mỗi commit là một lần sửa, vì đề yêu cầu lặp lại quy trình "push, kiểm tra, sửa" trên tab Actions.
