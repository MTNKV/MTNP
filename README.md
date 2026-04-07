<!DOCTYPE html>
<html lang="ru">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Митин Кирилл | Видеограф</title>
    <link rel="preconnect" href="https://fonts.googleapis.com">
    <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
    <link href="https://fonts.googleapis.com/css2?family=Inter:wght@300;400;500;600;700&display=swap" rel="stylesheet">
    <style>
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
        }

        body {
            font-family: 'Inter', -apple-system, BlinkMacSystemFont, sans-serif;
            background-color: #000;
            color: #fff;
            line-height: 1.6;
        }

        /* Navigation */
        nav {
            position: fixed;
            top: 0;
            width: 100%;
            padding: 20px 5%;
            background: rgba(0, 0, 0, 0.9);
            backdrop-filter: blur(10px);
            z-index: 1000;
            display: flex;
            justify-content: space-between;
            align-items: center;
            border-bottom: 1px solid rgba(255, 255, 255, 0.1);
        }

        .logo {
            font-size: 24px;
            font-weight: 700;
            letter-spacing: -0.5px;
        }

        .nav-links {
            display: flex;
            gap: 30px;
            list-style: none;
        }

        .nav-links a {
            color: #fff;
            text-decoration: none;
            font-size: 14px;
            font-weight: 500;
            transition: opacity 0.3s;
            cursor: pointer;
        }

        .nav-links a:hover {
            opacity: 0.7;
        }

        .nav-links a.active {
            border-bottom: 2px solid #fff;
            padding-bottom: 2px;
        }

        /* Main Content */
        main {
            margin-top: 80px;
            min-height: 100vh;
            padding: 40px 5%;
        }

        .page {
            display: none;
            animation: fadeIn 0.5s;
        }

        .page.active {
            display: block;
        }

        @keyframes fadeIn {
            from { opacity: 0; transform: translateY(20px); }
            to { opacity: 1; transform: translateY(0); }
        }

        /* Works Page */
        .works-grid {
            display: grid;
            grid-template-columns: repeat(auto-fill, minmax(320px, 1fr));
            gap: 30px;
            max-width: 1400px;
            margin: 0 auto;
        }

        .video-item {
            background: #111;
            border-radius: 12px;
            overflow: hidden;
            transition: transform 0.3s, box-shadow 0.3s;
            cursor: pointer;
            display: flex;
            flex-direction: column;
        }

        .video-item:hover {
            transform: translateY(-5px);
            box-shadow: 0 20px 40px rgba(255, 255, 255, 0.1);
        }

        .thumbnail-container {
            position: relative;
            width: 100%;
            padding-bottom: 56.25%;
            overflow: hidden;
            background: #000;
        }

        .thumbnail-img {
            position: absolute;
            top: 0;
            left: 0;
            width: 100%;
            height: 100%;
            object-fit: cover;
            transition: transform 0.3s ease;
        }

        .video-item:hover .thumbnail-img {
            transform: scale(1.05);
        }

        .play-overlay {
            position: absolute;
            top: 50%;
            left: 50%;
            transform: translate(-50%, -50%);
            font-size: 3em;
            color: white;
            text-shadow: 0 2px 6px rgba(0,0,0,0.6);
            opacity: 0;
            transition: opacity 0.3s;
            pointer-events: none;
        }

         .video-item:hover .play-overlay {
            opacity: 1;
        }

        .video-title {
            padding: 15px 15px;
            font-size: 16px;
            font-weight: 500;
        }

        /* Modal Styles */
        .modal {
            display: none;
            position: fixed;
            z-index: 2000;
            left: 0;
            top: 0;
            width: 100%;
            height: 100%;
            background-color: rgba(0, 0, 0, 0.9);
            align-items: center;
            justify-content: center;
        }

        .modal-content {
            position: relative;
            width: 90%;
            max-width: 900px;
            max-height: 80vh;
        }

        .close-modal {
            position: absolute;
            top: -35px;
            right: 0;
            color: white;
            font-size: 2.5em;
            font-weight: bold;
            cursor: pointer;
            z-index: 2001;
        }

        .modal-video {
            width: 100%;
            height: auto;
            border-radius: 12px;
        }

        /* About Page */
        .about-container {
            max-width: 800px;
            margin: 0 auto;
            text-align: center;
        }

        .avatar-container {
            margin-bottom: 40px;
        }

        .avatar {
            width: 200px;
            height: 200px;
            border-radius: 50%;
            object-fit: cover;
            border: 4px solid rgba(255, 255, 255, 0.2);
            box-shadow: 0 10px 40px rgba(0, 0, 0, 0.5);
        }

        .about-name {
            font-size: 48px;
            font-weight: 700;
            margin-bottom: 10px;
            letter-spacing: -1px;
        }

        .about-title {
            font-size: 20px;
            color: #888;
            margin-bottom: 30px;
        }

        .about-text {
            font-size: 18px;
            line-height: 1.8;
            margin-bottom: 40px;
            color: #ccc;
        }

        .social-links {
            display: flex;
            justify-content: center;
            gap: 20px;
            flex-wrap: wrap;
            margin-top: 30px;
        }

        .social-link {
            display: inline-flex;
            align-items: center;
            gap: 10px;
            padding: 15px 25px;
            background: rgba(255, 255, 255, 0.1);
            border: 1px solid rgba(255, 255, 255, 0.2);
            border-radius: 50px;
            color: #fff;
            text-decoration: none;
            font-size: 14px;
            font-weight: 500;
            transition: all 0.3s;
            backdrop-filter: blur(10px);
        }

        .social-link:hover {
            background: rgba(255, 255, 255, 0.2);
            transform: translateY(-2px);
            box-shadow: 0 10px 30px rgba(0, 0, 0, 0.3);
        }

        .social-link.phone {
            background: rgba(0, 255, 136, 0.1);
            border-color: rgba(0, 255, 136, 0.3);
        }

        .social-link.phone:hover {
            background: rgba(0, 255, 136, 0.2);
        }

        .social-icon {
            width: 20px;
            height: 20px;
        }

        /* Mobile Responsive */
        @media (max-width: 768px) {
            .nav-links {
                gap: 15px;
            }

            .works-grid {
                grid-template-columns: 1fr;
            }

            .about-name {
                font-size: 32px;
            }

            .social-links {
                flex-direction: column;
                align-items: center;
            }

            .social-link {
                width: 100%;
                max-width: 300px;
                justify-content: center;
            }
        }
    </style>
</head>
<body>
    <nav>
        <div class="logo">КИРИЛЛ МИТИН</div>
        <ul class="nav-links">
            <li><a href="#" class="nav-link active" data-page="works">Работы</a></li>
            <li><a href="#" class="nav-link" data-page="about">Обо мне</a></li>
        </ul>
    </nav>

    <main>
        <!-- Works Page -->
        <div id="works" class="page active">
            <div class="works-grid">
                <!-- Video Item 1 -->
                <div class="video-item" onclick="openVideo('https://downloader.disk.yandex.ru/disk/1e115e7c4777310f24954fe97332f77a8053d56715231c057c47bd4b673c63e5/69d5a2e0/UtwJ1kAuXgyzjB8ixwChKsxutLzneYfIbFY-h0mOp01qQu5OMrDTtrRmOKtQCCN3G1CFsTOXayKUdf7G-KSyqg%3D%3D?uid=0&filename=5_%D0%97%D0%B0%D0%BA%D1%80%D1%8B%D1%82%D0%B8%D0%B5%20%D0%A2%D1%80%D0%B5%D1%82%D1%8C%D0%B5%D0%B3%D0%BE%20%D0%A2%D1%80%D1%83%D0%B4%D0%BE%D0%B2%D0%BE%D0%B3%D0%BE%20%D1%81%D0%B5%D0%BC%D0%B5%D1%81%D1%82%D1%80%D0%B0%202025.mp4.wav.mp4&disposition=attachment&hash=zmbGYWz398JbBM/t4OoJgQnfs/MZhrpcWlUHa1%2Bo4qRfTIECLZq1EWaK6FtXkD31q/J6bpmRyOJonT3VoXnDag%3D%3D%3A&limit=0&content_type=video%2Fmp4&owner_uid=1510485350&fsize=196941199&hid=59fc8b7e6e0ff08624ae0a03a117cc87&media_type=video&tknv=v3', 1)">
                    <div class="thumbnail-container">
                        <img src="images/preview_vid_1.jpg" alt="Закрытие Третьего Трудового семестра 2025" class="thumbnail-img">
                        <div class="play-overlay">▶</div>
                    </div>
                    <h3 class="video-title" data-title-id="1">Закрытие Третьего Трудового семестра 2025</h3>
                </div>

                <!-- Video Item 2 -->
                <div class="video-item" onclick="openVideo('https://downloader.disk.yandex.ru/disk/e4b11d8d68ac6282710d87f67fed7988a06097a0ad29a72d52011b185869f0bf/69d5a322/UtwJ1kAuXgyzjB8ixwChKnm_WD4EZSZizDygPQBtV-LTyIL68yipmERrZF2FbprMBhikvHX1PUd1YsLr5oK42g%3D%3D?uid=0&filename=%D1%84%D0%B8%D0%BD%D0%B0%D0%BB%2015.mp4&disposition=attachment&hash=005FbtfkqIlBTGuE/Q/ArU26eNy5RwFabLHjrzxMlfWRo2rNmVh8kHgK7No774bKq/J6bpmRyOJonT3VoXnDag%3D%3D%3A&limit=0&content_type=video%2Fmp4&owner_uid=1510485350&fsize=230431749&hid=310826eb52dbc70cb96e5bf818f6895f&media_type=video&tknv=v3', 2)">
                    <div class="thumbnail-container">
                        <img src="images/preview_vid_2.jpg" alt="Финал 15" class="thumbnail-img">
                        <div class="play-overlay">▶</div>
                    </div>
                    <h3 class="video-title" data-title-id="2">Финал 15</h3>
                </div>

                <!-- Video Item 3 -->
                <div class="video-item" onclick="openVideo('https://downloader.disk.yandex.ru/disk/5bca4d6cd4dc2990b6e67e03b7c1721da27f757bae5b0ee35ae3e4d1592cc55e/69d5a341/UtwJ1kAuXgyzjB8ixwChKtibOXeXpjuyAR6WampOhvRUB7Fix2ife5fCc3-htEalViFBkqjQeXq3H966Gg_txw%3D%3D?uid=0&filename=%D0%9A%D0%BB%D0%B8%D0%BF%20%D0%92%D0%B5%D1%80%D1%81%D0%B8%D1%8F%203.3.mp4.mov&disposition=attachment&hash=Xo8xtxz/86vzeboXyD/LwWamjnINZZaZy2CxgQWWXocjNgTYxDcqq4Sb6E8TbweKq/J6bpmRyOJonT3VoXnDag%3D%3D%3A&limit=0&content_type=video%2Fquicktime&owner_uid=1510485350&fsize=600065871&hid=8ade8d3f5ca9064dcc971495dce6a0fb&media_type=video&tknv=v3', 3)">
                    <div class="thumbnail-container">
                        <img src="images/preview_vid_3.jpg" alt="Клип Версия 3.3" class="thumbnail-img">
                        <div class="play-overlay">▶</div>
                    </div>
                    <h3 class="video-title" data-title-id="3">Клип Версия 3.3</h3>
                </div>

                <!-- Video Item 4 -->
                <div class="video-item" onclick="openVideo('https://downloader.disk.yandex.ru/disk/51f6325946ad0bc88e815a7e5544325531e2a808118c2989f085544d2833e102/69d5a356/UtwJ1kAuXgyzjB8ixwChKriX18XppKm2TObM9X7tRfGxxB5yPgNXHrCuYZVenm0FDakc7iCZxB2Lk4AuP6uXeQ%3D%3D?uid=0&filename=%D1%81%D0%B2%20%D0%A0%D0%B8%D0%BB%D1%81%202.mp4&disposition=attachment&hash=VKKMWetZpmIrRTTWL4QxY7M3mo%2BUGXdvD2Ng9qk7VQIAP6ib3j/q9/fdaogynHVzq/J6bpmRyOJonT3VoXnDag%3D%3D%3A&limit=0&content_type=video%2Fmp4&owner_uid=1510485350&fsize=65514108&hid=6d74abdcc34a06e06e6f3143bbf5e946&media_type=video&tknv=v3', 4)">
                    <div class="thumbnail-container">
                        <img src="images/preview_vid_4.jpg" alt="Свадьба Рилс 2" class="thumbnail-img">
                        <div class="play-overlay">▶</div>
                    </div>
                    <h3 class="video-title" data-title-id="4">Свадьба Рилс 2</h3>
                </div>

                 <!-- Video Item 5 -->
                 <div class="video-item" onclick="openVideo('https://downloader.disk.yandex.ru/disk/10c01674152a421087513fe28b508c6f47645e41c9a460c75b885a773556b65f/69d5a36a/UtwJ1kAuXgyzjB8ixwChKqwO2wgYMihYu05_TokzUtcOn8JwGhHvCIPazkz9__qWXhoe6IyrPYq_6SDG_w4LGw%3D%3D?uid=0&filename=%D1%81%D0%B2%20%D0%A0%D0%B8%D0%BB%D1%81%201.mp4&disposition=attachment&hash=%2Br/QS60O/RQD94IDhHhLXjFLEo%2B4WXRqtSoK3Vk7DgcKXzJ%2BgwUncoQLqZ3ipxrSq/J6bpmRyOJonT3VoXnDag%3D%3D%3A&limit=0&content_type=video%2Fmp4&owner_uid=1510485350&fsize=76453591&hid=ea0d8e7b97c372f6e634e66c55ca5707&media_type=video&tknv=v3', 5)">
                    <div class="thumbnail-container">
                        <img src="images/preview_vid_5.jpg" alt="Свадьба Рилс 1" class="thumbnail-img">
                        <div class="play-overlay">▶</div>
                    </div>
                    <h3 class="video-title" data-title-id="5">Свадьба Рилс 1</h3>
                </div>

                <!-- Video Item 6 -->
                <div class="video-item" onclick="openVideo('https://downloader.disk.yandex.ru/disk/80c0483d23590094b7a2b67e83bf99922fa58f3c2f91222e311d9c7cbdd260ec/69d5adb3/UtwJ1kAuXgyzjB8ixwChKhWunbLSlcWXgXX3_pBvGpHPvPrLPEbgmEZKhFSfYc0zZREwp2Zsy5N12xBWpkRXPw%3D%3D?uid=0&filename=%D0%9E%D0%B1%D0%BB%20%D0%BB%D0%B8%D0%B4%D0%B5%D1%80%201%D0%B4%D0%B5%D0%BD.mp4&disposition=attachment&hash=vnFY9wxpmB1wPtMOsG539%2BX9dM7sWGGvzcGzQd83xYI1/ARfUBcyYSMHLMGVQdVEq/J6bpmRyOJonT3VoXnDag%3D%3D%3A&limit=0&content_type=video%2Fmp4&owner_uid=1510485350&fsize=437913407&hid=31fbd5f8c0801ce93d0cdf0916151cbf&media_type=video&tknv=v3', 6)">
                    <div class="thumbnail-container">
                        <img src="images/preview_vid_6.jpg" alt="Обл лидер 1ден" class="thumbnail-img">
                        <div class="play-overlay">▶</div>
                    </div>
                    <h3 class="video-title" data-title-id="6">Обл лидер 1ден</h3>
                </div>

                <!-- Video Item 7 -->
                <div class="video-item" onclick="openVideo('https://downloader.disk.yandex.ru/disk/95e7d83a145f5ed743d08be6c297ed90f19f103769f896304901cc2fed55a831/69d5adca/nQwMspwzOpEamh7d37xfvJkzo2YZLk5Yqy_uEAPkqVxnpTAYRtWO0J6Eef2uVc_lDB4J-U1jsO_PCkL_yDbagA%3D%3D?uid=0&filename=%D0%9E%D0%B1%D0%BB%20%D0%BB%D0%B8%D0%B4%D0%B5%D1%80%20%D0%B4%D0%B5%D0%BD%D1%8C%202.mp4&disposition=attachment&hash=xlosJt6twRGfiZEaXxtt8ANm0uBfdb20B29M1CvtWeb0CLrUvoaq0I2j0u2BwQwWq/J6bpmRyOJonT3VoXnDag%3D%3D%3A&limit=0&content_type=video%2Fmp4&owner_uid=1510485350&fsize=241148433&hid=8da40776b5691235c74856ea8ba3c403&media_type=video&tknv=v3', 7)">
                    <div class="thumbnail-container">
                        <img src="images/preview_vid_7.jpg" alt="Обл лидер день 2" class="thumbnail-img">
                        <div class="play-overlay">▶</div>
                    </div>
                    <h3 class="video-title" data-title-id="7">Обл лидер день 2</h3>
                </div>

                <!-- Video Item 8 -->
                <div class="video-item" onclick="openVideo('https://downloader.disk.yandex.ru/disk/a84b98ebb14e2e15c74f46c5632a4f5d90869fc5967e9bb826a4e34a2bf589f8/69d5addf/UtwJ1kAuXgyzjB8ixwChKqYCwCHwd8E3I82gS8XLmbsf7Uh1ro3Gp9SJF7SXabBfkb1KPDPit0xzh26xX8TCQQ%3D%3D?uid=0&filename=%D0%A3%D0%9F.mov&disposition=attachment&hash=M7ATmy9vzY7Kgv2YntJEMxXSLFBYDXhukSXBjQqNSBjpAGhEYHKK5ziAHbVb971Hq/J6bpmRyOJonT3VoXnDag%3D%3D%3A&limit=0&content_type=video%2Fquicktime&owner_uid=1510485350&fsize=86631422&hid=f3bbd964258362f91f9bfab32304b17a&media_type=video&tknv=v3', 8)">
                    <div class="thumbnail-container">
                        <img src="images/preview_vid_8.jpg" alt="УП" class="thumbnail-img">
                        <div class="play-overlay">▶</div>
                    </div>
                    <h3 class="video-title" data-title-id="8">УП</h3>
                </div>

                <!-- Video Item 9 -->
                <div class="video-item" onclick="openVideo('https://downloader.disk.yandex.ru/disk/1b3b959ceecd810085476b49f2a24fd2b5972dc015d81dc65a6f993af92588ad/69d5b024/UtwJ1kAuXgyzjB8ixwChKmNlCcgQ9ZB0xFQIJp234Kw_byMt8K2_JNFMip2zpZmPK9O4AGcJVP5Ls1e92LJRPg%3D%3D?uid=0&filename=%D0%9A%D0%BE%D1%80%D0%BE%D1%82%D0%BA%D0%B8%D0%B9%20%D0%9C%D0%B5%D1%82%D1%80%20%D0%A1%D1%82%D1%83%D0%B4%D0%92%D0%B5%D1%81%D0%BD%D0%B02026.mp4&disposition=attachment&hash=2WJrNYB1Aa3TWKVhUMRkf9KUhV0zlBsjgshQxQdaN1OhEFveZSmLV8Yibhh51ytHq/J6bpmRyOJonT3VoXnDag%3D%3D%3A&limit=0&content_type=video%2Fmp4&owner_uid=1510485350&fsize=610031216&hid=7d1ec68b145dd3f88736ce054d4c44c5&media_type=video&tknv=v3', 9)">
                    <div class="thumbnail-container">
                        <img src="images/preview_vid_9.jpg" alt="Короткий Метр СтудВесна2026" class="thumbnail-img">
                        <div class="play-overlay">▶</div>
                    </div>
                    <h3 class="video-title" data-title-id="9">Короткий Метр СтудВесна2026</h3>
                </div>

                <!-- Video Item 10 -->
                <div class="video-item" onclick="openVideo('https://downloader.disk.yandex.ru/disk/9e99ed0ba61f873d0bb9f3e0e21a10498465f5ba953104625ec20ff82f36c481/69d5b2d6/UtwJ1kAuXgyzjB8ixwChKmIkCgZsInWz7pHVs2w45pvxyFZ3PZUwgnolsOU-IsTUIUClWy1RWtfJ0n4Tox6pGQ%3D%3D?uid=0&filename=%D0%A4%D0%A0%D0%9C.mp4&disposition=attachment&hash=UECoS2iuSP/KWNsYfsxVGUbBdkaIbp4A2d93QFYwneh3EksWxoa2jq7luDDknYXAq/J6bpmRyOJonT3VoXnDag%3D%3D%3A&limit=0&content_type=video%2Fmp4&owner_uid=1510485350&fsize=58930211&hid=96e832c498ad3686a42630e888d56090&media_type=video&tknv=v3', 10)">
                    <div class="thumbnail-container">
                        <img src="images/preview_vid_10.jpg" alt="ФРМ" class="thumbnail-img">
                        <div class="play-overlay">▶</div>
                    </div>
                    <h3 class="video-title" data-title-id="10">ФРМ</h3>
                </div>

                <!-- Video Item 11 -->
                <div class="video-item" onclick="openVideo('https://downloader.disk.yandex.ru/disk/7a00b0042922b350f20c9cec19988887beb214485b316c1ff10ae1a664d88df1/69d5b2ec/UtwJ1kAuXgyzjB8ixwChKvvRlS2sX2ORhLHdhP2tmuJnKbkS3RRvIXFZyHh5WY63On7ssGogFwoavKlEUwiVQg%3D%3D?uid=0&filename=%D0%A4%D0%B8%D0%BB%D1%8C%D0%BC%20%D1%81%D0%B2%209.mp4&disposition=attachment&hash=Cilr2O7t8uk9wyivsRaX6P/QZhTjSI3kqHEExJZdcSxivskGDvaj50ksCY7zpv7Xq/J6bpmRyOJonT3VoXnDag%3D%3D%3A&limit=0&content_type=video%2Fmp4&owner_uid=1510485350&fsize=1436173846&hid=54653ff0113b060260a2ab883cbe47d2&media_type=video&tknv=v3', 11)">
                    <div class="thumbnail-container">
                        <img src="images/preview_vid_11.jpg" alt="Фильм св 9" class="thumbnail-img">
                        <div class="play-overlay">▶</div>
                    </div>
                    <h3 class="video-title" data-title-id="11">Фильм св 9</h3>
                </div>

                <!-- Video Item 12 -->
                <div class="video-item" onclick="openVideo('https://downloader.disk.yandex.ru/disk/8efa232a9852bad01795ee67bcd73d52463ddc22f254239397e8add559b8c4eb/69d5b303/UtwJ1kAuXgyzjB8ixwChKnanm7c4IUqwOHJ1AcqzeqyHgeW52zDEJuozAy_niTUKTv5-L1eWx_2gMyJgD3B0Sw%3D%3D?uid=0&filename=%D0%AD%D0%BF%D0%B8%D0%B7%D0%BE%D0%B4%2001.mp4&disposition=attachment&hash=w5TKJak51N9r9cXU3mmWwX9n3iRkK5X1sxKTNVfjI6BasnohzslZgHJT4vwZRoqvq/J6bpmRyOJonT3VoXnDag%3D%3D%3A&limit=0&content_type=video%2Fmp4&owner_uid=1510485350&fsize=452031792&hid=28d879856cb82b5915ae2b96836f0621&media_type=video&tknv=v3', 12)">
                    <div class="thumbnail-container">
                        <img src="images/preview_vid_12.jpg" alt="Эпизод 01" class="thumbnail-img">
                        <div class="play-overlay">▶</div>
                    </div>
                    <h3 class="video-title" data-title-id="12">Эпизод 01</h3>
                </div>

                <!-- Video Item 13 -->
                <div class="video-item" onclick="openVideo('https://downloader.disk.yandex.ru/disk/3c663894e7bd7045a7d11d5e2c449613c7b00b78a3627b8d664150c0080c7262/69d5b324/UtwJ1kAuXgyzjB8ixwChKrSGPE-off9S9zc22HpX5JU3R8RWPFoA0ayJeEWJ7McfySH6d_uEScYlVVoVml9bXQ%3D%3D?uid=0&filename=%D0%92%D0%B5%D1%81%D0%BD%D0%B0%202%20%D0%B4%D0%B5%D0%BD%D1%8C%20%20Remaster.mov&disposition=attachment&hash=tNUb7Zh9s9ShebexQq3KyWqdEjEuOgpXkZLRiQwbvzjRFGiSB679cq1P9k3S8nYMq/J6bpmRyOJonT3VoXnDag%3D%3D%3A&limit=0&content_type=video%2Fquicktime&owner_uid=1510485350&fsize=321633614&hid=a754dd19f94e6991b7751a9cdaacb045&media_type=video&tknv=v3', 13)">
                    <div class="thumbnail-container">
                        <img src="images/preview_vid_13.jpg" alt="Весна 2 день  Remaster" class="thumbnail-img">
                        <div class="play-overlay">▶</div>
                    </div>
                    <h3 class="video-title" data-title-id="13">Весна 2 день  Remaster</h3>
                </div>

                <!-- Video Item 14 -->
                <div class="video-item" onclick="openVideo('https://downloader.disk.yandex.ru/disk/e8b0d78cd8d69d98e3ba00e36cd25f0ee33c282713b8796431cd91f00c12c73e/69d5b336/UtwJ1kAuXgyzjB8ixwChKq-ncSmE0dHvmMXB9aZnLfJAhbJ_2AAasDs5ehR4UjdBI46c6Xy-iD0T4exUIzFYtw%3D%3D?uid=0&filename=%D0%92%D0%B5%D1%81%D0%BD%D0%B0%202026%20%D0%94%D0%B5%D0%BD%D1%8C%201.mp4&disposition=attachment&hash=qZoMuEtFdXVzAX5gcCusqNTeyNUJW888z2WbPulnhH7U0np%2BbZs9GmoeOv%2BKd/Oqq/J6bpmRyOJonT3VoXnDag%3D%3D%3A&limit=0&content_type=video%2Fmp4&owner_uid=1510485350&fsize=103652040&hid=2958f75a9d8c5e44d009b80ba6971b01&media_type=video&tknv=v3', 14)">
                    <div class="thumbnail-container">
                        <img src="images/preview_vid_14.jpg" alt="Весна 2026 День 1" class="thumbnail-img">
                        <div class="play-overlay">▶</div>
                    </div>
                    <h3 class="video-title" data-title-id="14">Весна 2026 День 1</h3>
                </div>

            </div>
        </div>

        <!-- About Page -->
        <div id="about" class="page">
            <div class="about-container">
                <div class="avatar-container">
                    <img src="images/Avatar.jpg" alt="Митин Кирилл" class="avatar">
                </div>
                <h1 class="about-name">Митин Кирилл</h1>
                <p class="about-title">Видеограф</p>
                <p class="about-text">
                    Занимаюсь видеосъёмкой уже 3 года. Снимаю свадьбы, форумы, студенческие работы, концерты и многое другое.
                    Создаю качественный видеоконтент, который помогает сохранить ваши важные моменты и донести идеи до аудитории.
                </p>

                <div class="social-links">
                    <a href="https://t.me/MTN_KV" target="_blank" class="social-link">
                        <svg class="social-icon" viewBox="0 0 24 24" fill="currentColor">
                            <path d="M12 0C5.373 0 0 5.373 0 12s5.373 12 12 12 12-5.373 12-12S18.627 0 12 0zm5.894 8.221l-1.97 9.28c-.145.658-.537.818-1.084.508l-3-2.21-1.446 1.394c-.14.18-.357.295-.6.295l.213-3.054 5.56-5.022c.242-.213-.054-.334-.373-.121L8.32 13.617l-2.96-.924c-.64-.203-.658-.64.135-.954l11.566-4.458c.538-.196 1.006.128.832.941z"/>
                        </svg>
                        Telegram
                    </a>
                    <a href="https://vk.com/mtn_kv" target="_blank" class="social-link">
                        <svg class="social-icon" viewBox="0 0 24 24" fill="currentColor">
                            <path d="M12.725 0H11.27C5.403 0 0 4.904 0 11.434v1.11C0 19.074 5.403 24 11.27 24h1.455c5.867 0 11.27-4.926 11.27-11.456v-1.11C24 4.904 18.597 0 12.725 0zm5.89 16.226h-1.12c-.425 0-.556-.226-1.323-1.006-.668-.668-1.208-.853-1.405-.853-.197 0-.25.056-.25.324v1.02c0 .226-.07.36-1.006.36-1.49 0-3.144-.908-4.31-2.594C7.44 12.38 6.74 9.884 6.44 9.116c-.07-.197-.14-.253-.38-.253h-1.12c-.282 0-.352.14-.352.295 0 .282.366 1.672 1.7 3.736 1.12 1.756 2.694 3.316 4.76 3.316.992 0 1.118-.226 1.118-.61v-1.407c0-.45.098-.548.424-.548.24 0 .653.12 1.616 1.048 1.09 1.09 1.273 1.568 1.883 1.568h1.12c.28 0 .42-.14.337-.424-.084-.28-1.554-3.792-3.212-5.388-.61-.576-.506-.478 1.982-3.666.226-.296.17-.352-.112-.352h-1.12c-.253 0-.463.112-.59.226-.408.38-1.273 1.365-1.526 1.728-.422.59-.788.66-1.077.66-.28 0-.38-.07-.38-.422V4.83c0-.38-.112-.45-.436-.45H8.06c-.394 0-.506.182-.506.422v2.33c0 .24-.112.282-.338.282-.562 0-1.926-.852-2.75-2.434-.155-.282-.268-.394-.548-.394H2.797c-.31 0-.38.14-.38.295 0 .282.394 1.672 1.853 3.526.978 1.244 2.294 2.406 3.994 2.406.838 0 .95-.182.95-.668V6.83c0-.478.112-.576.478-.576.282 0 .76.14 1.88 1.273.866.88 1.006 1.31 1.484 1.31.282 0 .436-.056.436-.38v-1.81c0-.338.07-.408.338-.408h1.12c.24 0 .324.126.324.366v2.05c0 .268.126.366.21.366.17 0 .61-.098 1.245-1.132.38-.612 1.076-1.672 1.076-1.672.056-.098.155-.197.366-.197h1.12c.324 0 .394.168.324.394-.14.64-3.722 5.068-3.722 5.068-.296.478-.408.682 0 1.132.296.338 1.273 1.273 1.926 2.024.908 1.048 1.596 1.926 1.78 2.536.197.576-.112.866-.696.866z"/>
                        </svg>
                        ВКонтакте
                    </a>
                    <a href="https://итд.com/@kitiketstile" target="_blank" class="social-link">
                        <svg class="social-icon" viewBox="0 0 24 24" fill="currentColor">
                            <path d="M12 2C6.48 2 2 6.48 2 12s4.48 10 10 10 10-4.48 10-10S17.52 2 12 2zm-1 17.93c-3.95-.49-7-3.85-7-7.93 0-.62.08-1.21.21-1.79L9 15v1c0 1.1.9 2 2 2v1.93zm6.9-2.54c-.26-.81-1-1.39-1.9-1.39h-1v-3c0-.55-.45-1-1-1H8v-2h2c.55 0 1-.45 1-1V7h2c1.1 0 2-.9 2-2v-.41c2.93 1.19 5 4.06 5 7.41 0 2.08-.8 3.97-2.1 5.39z"/>
                        </svg>
                        ИТД
                    </a>
                    <a href="tel:+79534228939" class="social-link phone">
                        <svg class="social-icon" viewBox="0 0 24 24" fill="currentColor">
                            <path d="M6.62 10.79c1.44 2.83 3.76 5.14 6.59 6.59l2.2-2.2c.27-.27.67-.36 1.02-.24 1.12.37 2.33.57 3.57.57.55 0 1 .45 1 1V20c0 .55-.45 1-1 1-9.39 0-17-7.61-17-17 0-.55.45-1 1-1h3.5c.55 0 1 .45 1 1 0 1.25.2 2.45.57 3.57.11.35.03.74-.25 1.02l-2.2 2.2z"/>
                        </svg>
                        +7 (953) 422-89-39
                    </a>
                </div>
            </div>
        </div>
    </main>

    <!-- Modal for Video Player -->
    <div id="videoModal" class="modal">
        <span class="close-modal" onclick="closeModal()">&times;</span>
        <div class="modal-content">
            <video id="modalVideoPlayer" class="modal-video" controls>
                <!-- Source will be injected by JS -->
            </video>
        </div>
    </div>

    <script>
        // Navigation
        const navLinks = document.querySelectorAll('.nav-link');
        const pages = document.querySelectorAll('.page');

        navLinks.forEach(link => {
            link.addEventListener('click', (e) => {
                e.preventDefault();

                const targetPage = link.getAttribute('data-page');

                // Update active nav link
                navLinks.forEach(l => l.classList.remove('active'));
                link.classList.add('active');

                // Show target page
                pages.forEach(page => {
                    page.classList.remove('active');
                    if (page.id === targetPage) {
                        page.classList.add('active');
                    }
                });

                // Scroll to top
                window.scrollTo({ top: 0, behavior: 'smooth' });
            });
        });

        // --- Modal Video Functions ---
        const modal = document.getElementById('videoModal');
        const videoPlayer = document.getElementById('modalVideoPlayer');

        function openVideo(videoSrc, titleId) {
            // Set the source of the video player
            videoPlayer.src = videoSrc;
            videoPlayer.load();
            videoPlayer.play();

            // Update document title or other UI if needed
            document.title = `${VIDEO_TITLES[titleId] || 'Видео'} | Кирилл Митин`;

            // Display the modal
            modal.style.display = 'flex';
            document.body.style.overflow = 'hidden';
        }

        function closeModal() {
            // Pause and reset the video player
            videoPlayer.pause();
            videoPlayer.currentTime = 0;
            videoPlayer.src = '';

            // Hide the modal
            modal.style.display = 'none';
            document.body.style.overflow = 'auto';
        }

        // Close modal when clicking outside the content
        modal.addEventListener('click', function(e) {
            if (e.target === modal) {
                closeModal();
            }
        });

        // Optional: Close modal with Escape key
        document.addEventListener('keydown', function(e) {
            if (e.key === 'Escape' && modal.style.display === 'flex') {
                closeModal();
            }
        });

        // --- Title Management Section ---
        // Edit titles here easily
        const VIDEO_TITLES = {
            1: 'Закрытие Третьего Трудового семестра 2025',
            2: 'Конкурсная работы 2025',
            3: 'Клип "ANIMAL DANCE',
            4: 'Свадебный рилс Вика и Вова 2',
            5: 'Свадебный рилс Вика и Вова 1',
            6: 'Областной студ.лидер 2025, день 2',
            7: 'Областной студ.лидер 2025, день 1',
            8: 'Управленческая платформа 2025',
            9: 'К/Ф "Место Силы"',
            10: 'Форум рабочей молодежи 2025',
            11: 'Фильм св 9',
            12: 'К/Ф "Побег"',
            13: 'Весна ВГТУ 2026 День',
            14: 'Весна ВГТУ 2026 День 1'
        };

        // Update all titles on page load based on the object above
        document.addEventListener('DOMContentLoaded', () => {
            const titleElements = document.querySelectorAll('.video-title[data-title-id]');
            titleElements.forEach(el => {
                const id = el.getAttribute('data-title-id');
                const title = VIDEO_TITLES[id];
                if (title) {
                    el.textContent = title;
                }
            });
        });

    </script>
</body>
</html>
