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

    - Gọi hàm [`vorbis_analysis_init()`](https://github.com/long-in-hust/vorbis/blob/f1d134dac3636582ba9f432b5927ef6e3a68654d/lib/block.c#L296) và khởi tạo để gắn các tham số để tra về sau, khi thực hiện phép biến đổi FFT và MDCT. Hàm cũng đồng thời ghi chỉ số để tra trong mảng các bảng ánh xạ cửa sổ tương ứng với các kích thước block ngắn và dài, rồi mã hóa codebook. Ngoài ra, còn lấy các đặc tính cảm nhận của âm thanh được định nghĩa sẵn cùng thư viện để chuẩn bị áp dụng cho khối âm thanh và khởi tạo bộ nhớ cho các con trỏ chỉ vào dữ liệu PCM và các khối lưu trữ. Hàm cũng gọi `_ve_envelope_init()` để  chuẩn bị các tham số cho việc phát hiện các thay đổi âm lượng nhanh và xác định loại block dài/ngắn thích hợp cho từng đoạn âm thanh.

    - Gọi [`vorbis_block_init()`](https://github.com/long-in-hust/vorbis/blob/main/lib/block.c#L77) để khởi tạo một vorbis block, gán trạng thái xử lý âm thanh tương ứng.

    - Khởi tạo luồng bit ogg bằng hàm `ogg_stream_init()`. Hàm này ở trong thư viện libogg.

    - Dựng trước 3 gói header ogg là main/identification, comments, setup bằng hàm [`vorbis_analysis_headerout`](https://github.com/long-in-hust/vorbis/blob/f1d134dac3636582ba9f432b5927ef6e3a68654d/lib/info.c#L594). Các header này sẽ được đẩy trước vào tệp OGG đầu ra bằng hàm `ogg_stream_packetin()`

    - Trong vòng lặp xử lý cho đến khi luồng bit vorbis kết thúc:

        - Gọi hàm `vorbis_analysis_buffer()` để cấp phát 1 khoảng buffer (với bản codec chính thức của xiph, buffer sẽ chứa được 1024 mẫu/kênh) cho mỗi kênh.

        - Gọi con trỏ hàm (thành viên `read_samples` của đối tượng `enc_opts`, với đầu vào là WAV hoặc RAW, hàm được gán cho con trỏ là hàm `wav_read`) để ghi 1024 mẫu dữ liệu vào buffer vừa tạo

        - Gọi hàm `vorbis_analysis_blockout()` để kiểm tra số sample đọc được đã đủ lập thành 1 block (ngắn hoặc dài hay chưa). Nếu chưa, chương trình sẽ quay lại đọc tiếp các sample tiếp theo và thêm vào buffer. Nếu rồi, dùng `_ve_envelope_search()` để do các thay đổi âm lượng và xác định block tiếp theo nên dùng ngắn hay dài.

        - Gọi hàm phân tích chính `vorbis_analysis()`.

        - Chuyển tiếp sang hàm [`mapping0_forward()`](https://github.com/long-in-hust/vorbis/blob/main/lib/mapping0.c#L230). Hiện tại vorbis chỉ mới định nghĩa một hàm chuyển tiếp phân tích duy nhất.

        - Gọi hàm [`_vorbis_apply_window`](https://github.com/long-in-hust/vorbis/blob/main/lib/window.c#L2102). Từ kích thước block, sẽ chọn bảng ánh xạ cửa sổ tương ứng. Thay vi sử dụng hàm tính toán cửa sổ, thư viện chính thức của Xiph đã sử dụng các bảng ánh xạ tương ứng với các số mẫu được chủân hóa. Kích thước khối và cửa sổ là các lũy thừa cơ số 2, với giá trị từ 64 đến 8192. Các bảng này được đặt trong một mảng là [`vwin`](https://github.com/long-in-hust/vorbis/blob/main/lib/window.c#L2087). Sau đó, vùng có chồng lẫn với hai khối trước và sau sẽ được nhân với các giá trị cửa sổ tương ứng tại mỗi mẫu, vùng ở giữa được giữ nguyên, và vùng nằm hai bên (ngoài) hai khoảng chồng lấn sẽ được đặt thành 0. Điều này là do ở các khối liền kề, các mẫu này đã được tính bằng 1 hoặc nhân với hàm cửa sổ khác.

        - Gọi hàm [`mdct_forward`](https://github.com/long-in-hust/vorbis/blob/main/lib/mdct.c#L492) để thực hiện phép MDCT.

        - Gọi hàm [`drft_forward`](https://github.com/long-in-hust/vorbis/blob/main/lib/smallft.c#L1231) để tính phổ FFT.




### Các bước khởi tạo trong `vorbis_encode_setup_init()`

Hàm [`vorbis_encode_setup_init()`](https://github.com/long-in-hust/vorbis/blob/f1d134dac3636582ba9f432b5927ef6e3a68654d/lib/vorbisenc.c#L682) hoàn tất các thông số đã được chọn bởi các bước setup trước đó. Hàm chưa đọc PCM và chưa tạo packet âm thanh; nó ghi cấu hình vào `vorbis_info` và `codec_setup_info` để các bước khởi tạo DSP và phân tích về sau sử dụng.

1. **Kiểm tra setup và số kênh.** Hàm lấy `codec_setup_info` từ `vi->codec_setup`, kiểm tra cấu trúc này tồn tại, số kênh từ 1 đến 255 và template `hi->setup` đã được chọn. Template thường được thiết lập bởi `vorbis_encode_setup_vbr()` hoặc `vorbis_encode_setup_managed()`. Thiếu template hoặc số kênh ngoài giới hạn sẽ làm hàm trả lỗi.

2. **Giới hạn tham số nội bộ.** `hi->ath_floating_dB` được giới hạn trong khoảng -200 đến -80 dB; `hi->amplitude_track_dBpersec` được giới hạn từ -99999 đến 0. Việc này giữ các tham số psychoacoustic trong miền hợp lý.

3. **Khóa cấu hình và chọn kích thước block.** `hi->set_in_stone = 1` đánh dấu setup đã chốt; các yêu cầu SET qua `vorbis_encode_ctl()` sau thời điểm này có thể bị từ chối. Tiếp đó, `vorbis_encode_blocksize_setup()` lấy kích thước block ngắn và dài từ template cùng `hi->base_setting`, có xét các cờ cho phép block ngắn/dài. Nếu hai kích thước bằng nhau, `singleblock` được bật và các cấu hình riêng cho block dài/chuyển tiếp được bỏ qua.

4. **Thiết lập floor.** Với mỗi phần tử trong `setup->floor_mappings`, `vorbis_encode_floor_setup()` tạo tham số floor từ `floor_books`, `floor_params` và `floor_mapping_list`. Floor mô tả đường bao phổ được lượng tử hóa cho từng kênh/submap khi xử lý block.

5. **Thiết lập psychoacoustics toàn cục và stereo.** `vorbis_encode_global_psych_setup()` cấu hình tham số phát hiện/trigger block và các tham số psychoacoustic dùng chung. `vorbis_encode_global_stereo()` khởi tạo các tham số stereo theo template và chất lượng đã chọn.

6. **Thiết lập noise normalization.** `vorbis_encode_psyset_setup()` được gọi cho các slot 0 và 1 bằng bảng điểm bắt đầu, partition và threshold từ template. Nếu không phải `singleblock`, hàm còn thiết lập slot 2 và 3. Các slot này giữ cấu hình psychoacoustic/chuẩn hóa nhiễu ứng với các loại block khác nhau.

7. **Thiết lập các tham số masking cho từng loại block.** Hàm gọi các helper theo cấu hình trong template:
   - `vorbis_encode_tonemask_setup()` dựng tham số che lấp tone.
   - `vorbis_encode_compand_setup()` dựng tham số noise companding.
   - `vorbis_encode_peak_setup()` thiết lập peak guarding.
   - `vorbis_encode_noisebias_setup()` thiết lập noise bias và noise guard; slot impulse có thể nhận thêm `hi->impulse_noisetune`.

   Những helper này được gọi riêng cho các slot impulse, padding, transition và long block. Một số slot dùng bảng điều chỉnh riêng; nếu `singleblock` bật, slot 2 và 3 không cần cấu hình.

8. **Thiết lập ATH.** `vorbis_encode_ath_setup()` ghi tham số Absolute Threshold of Hearing cho slot 0 và 1, và cho slot 2, 3 nếu dùng nhiều loại block. ATH là thành phần của mô hình nghe, giúp encoder xác định mức chi tiết phổ cần giữ.

9. **Thiết lập mapping và residue.** `vorbis_encode_map_n_res_setup()` tạo cấu hình mapping/residue từ template và `hi->base_setting`, bao gồm quan hệ giữa các kênh, floor và residue. Những cấu hình này sẽ được dùng khi mapping forward mã hóa từng block.

10. **Ghi bitrate và cấu hình quản lý bitrate.** Nếu `hi->bitrate_av > 0`, giá trị này trở thành `vi->bitrate_nominal`; nếu không, bitrate danh định được ước lượng bằng `setting_to_approx_bitrate(vi)`. Hàm ghi `hi->bitrate_min` và `hi->bitrate_max` vào `vi->bitrate_lower` và `vi->bitrate_upper`. `vi->bitrate_window` được tính từ reservoir chia cho bitrate trung bình, hoặc bằng 0 nếu không có bitrate trung bình. Khi `hi->managed` bật, các giá trị average/min/max, reservoir, reservoir bias và damping được chép vào `ci->bi` để bitrate manager sử dụng trong quá trình mã hóa.

Khi hoàn tất, hàm trả về `0`. Sau đó `vorbis_analysis_init()` mới khởi tạo DSP state dùng cấu hình này; PCM chỉ được đưa vào ở vòng lặp phân tích về sau.