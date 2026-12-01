# Tài liệu mô tả Encoder của Vorbis I (bản mã chính thức của xiph)

## Miêu tả thuật toán

### Tổng quan

![Tổng quan thuật toán](img/encoder/000-overview.png)

Các hàm quan trọng sẽ được gọi:

- `main()` ([**vorbis-tool/oggenc/oggenc.c**](https://github.com/long-in-hust/vorbis-tools/blob/main/oggenc/oggenc.c#L98)) - Entrypoint của chương trình.

- `parse_options()` (định nghĩa trong [oggenc.c, dòng 735](https://github.com/long-in-hust/vorbis-tools/blob/main/oggenc/oggenc.c#L735)) được gọi [tại oggenc.c, dòng 127](https://github.com/long-in-hust/vorbis-tools/blob/main/oggenc/oggenc.c#L127) để parse các tùy chọn được xác định trong lệnh cli vào.

- Với mỗi tệp đầu vào, các bước tiếp theo xử lý như sau:
    
    - `build_comments()` được gọi để dựng vorbis comment
    - Xác thực đường dẫn của tệp đầu vào và đầu ra.

    - Gọi hàm mở tệp thông qua con trỏ hàm [`open_func`](https://github.com/long-in-hust/vorbis-tools/blob/main/oggenc/oggenc.c#L263) thuộc đối tượng [`input_format *format`](https://github.com/long-in-hust/vorbis-tools/blob/main/oggenc/audio.h#L19), con trỏ hàm đọc tệp sẽ được gán vào thành viên `read_samples`, trong khi nội dung âm thanh sẽ được lưu vào thành viên `readdata` của đối tượng [`enc_opts`](https://github.com/long-in-hust/vorbis-tools/blob/main/oggenc/encode.h#L103) sa khi đọc. Trong bài này, người thực hiện sẽ giả định tệp đầu vào có định dạng WAV. Do đó `open_func` sẽ gọi [`wav_open`](https://github.com/long-in-hust/vorbis-tools/blob/main/oggenc/audio.c#L628), hàm bọc bên ngoài [`wav_open_impl`](https://github.com/long-in-hust/vorbis-tools/blob/main/oggenc/audio.c#L426).

    - Nếu được yêu cầu resample, downmix, hoặc/và scale, các hàm setup tương ứng [`setup_resample()`](https://github.com/long-in-hust/vorbis-tools/blob/main/oggenc/oggenc.c#L428), [`setup_downmix()`](https://github.com/long-in-hust/vorbis-tools/blob/main/oggenc/oggenc.c#L439), [`setup_scaler()`](https://github.com/long-in-hust/vorbis-tools/blob/main/oggenc/oggenc.c#L451) sẽ được gọi.

    - Gọi hàm chính [`oe_encode()`](https://github.com/long-in-hust/vorbis-tools/blob/main/oggenc/encode.c#L207) để  bắt đầu mã hóa.

    - Gọi `vorbis_info_init()` để cấp phát bộ nhớ cho một đối tượng codec_setup.

    - Gọi `vorbis_encode_ctl()` (định nghĩa ở [đây](https://github.com/long-in-hust/vorbis/blob/f1d134dac3636582ba9f432b5927ef6e3a68654d/lib/vorbisenc.c#L1024)) để điều chỉnh các tham số theo yêu cầu.

    - Đặt các option nâng cao bằng hàm `set_advanced_encoder_options()`.

    - Gọi hàm [`vorbis_encode_setup_init()`](https://github.com/long-in-hust/vorbis-tools/blob/main/oggenc/encode.c#L350) (định nghĩa tại [đây](https://github.com/long-in-hust/vorbis/blob/f1d134dac3636582ba9f432b5927ef6e3a68654d/lib/vorbisenc.c#L682))
