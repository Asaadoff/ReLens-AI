# ReLens AI 1.2.0 — Windows üçün portativ bələdçi (özəl buraxılış namizədi)

ReLens AI icazəli əl testləri üçün **sizin yapışdırdığınız və ya idxal etdiyiniz** HTTP cavablarını müqayisə edir. Fərqləri deterministik şəkildə qruplaşdırır. İstəyə bağlı olaraq, kompüterdə quraşdırılmış Ollama modelləri və paketdəki rəsmi mənbələr indeksi ilə AI şərhi verir. Müşahidə və AI ehtimalı zəifliyin sübutu deyil; nəticələri özünüz yoxlayın. Proqram hədəf sayta sorğu göndərmir.

## Tələblər və başlatma

- Müasir brauzeri olan Windows x64. Bu namizəd Windows 11 x64-də yoxlanıb; Windows 10 və təmiz kompüter uyğunluğu hələ təsdiqlənməyib. Sınaq kompüterində adi istifadəçi hesabı kifayət edib.
- [Microsoft Visual C++ Redistributable 2015–2022 x64](https://aka.ms/vc14/vc_redist.x64.exe) əvvəlcədən quraşdırılmalıdır. ZIP sistem runtime DLL-lərini daxil etmir. Çatışmırsa, onu yalnız Microsoft-dan əldə edin; qeyri-rəsmi DLL saytlarından istifadə etməyin. Ayrıca Python və Node.js yenə də tələb olunmur.
- ZIP arxivini File Explorer-də **Extract All** ilə tam açın. `ReLens AI.exe`, yan fayllar və `resources` qovluğu bir yerdə qalmalıdır. Açılmış `ReLens AI` qovluğunda exe faylını başladın. Proqramı ZIP-in içindən açmayın.
- İstifadəçi üçün ayrıca Python və Node.js quraşdırılması tələb olunmur. Proqram rəqəmsal imzalanmayıb. Windows tanınmayan proqram barədə xəbərdarlıq edə və ya onu bloklaya bilər. Arxivin SHA-256 dəyərini və mənbəyini yayımlayan tərəflə yoxlayın, təşkilatınızın təhlükəsizlik qaydalarına əməl edin. Windows təhlükəsizliyini və antivirusu söndürməyin.
- Kiçik idarəetmə pəncərəsi yerli ünvanı göstərir. **Open again** ünvanı brauzerdə açır, **Copy address** onu köçürür, **Stop and exit** isə bu proqram prosesini dayandırır. Təkcə brauzer vərəqini bağlamaq proqramı dayandırmır.

## Yerli AI və oflayn istifadə

Müqayisə və tarixçə Ollama olmadan işləyir. AI təhlili və semantik axtarış üçün ayrıca quraşdırılmış Ollama, uyğun `qwen3:8b` və `nomic-embed-text:latest` modelləri lazımdır. ReLens AI Ollama quraşdırmır, modelləri avtomatik endirmir, məlumatı bulud AI xidmətinə göndərmir və API açarı istəmir. Uyğun modelləriniz artıq varsa, Ollama-nı başladın və pəncərədə **Retry AI** seçin.

İlk dəfə könüllü quraşdırma üçün Ollama-nı [rəsmi Windows səhifəsindən](https://ollama.com/download/windows) əldə edin, quraşdırıcını və sistem tələblərini yoxlayın. Sonra yalnız endirməyə razısınızsa, terminalda `ollama pull qwen3:8b` və `ollama pull nomic-embed-text:latest` əmrlərini özünüz icra edin. Modellər böyükdür və ReLens ZIP-inə daxil deyil. Eyni etiketin yeni versiyası fərqli digest daşıya bilər; proqram indeksi gizlicə dəyişmək əvəzinə uyğunluq xətası göstərir. AI sürəti və yaddaş tələbi kompüterdən asılıdır.

Proqram və istəyə bağlı modellər hazır olduqdan sonra deterministik müqayisə İnternetsiz işləyir. Ollama yerli işləyirsə və uyğun modellər varsa, AI də oflayn işləyə bilər. Yeni mənbə və ya model endirməsi yalnız sizin açıq hərəkətinizlə mümkündür. Proqram hədəfə sorğu, xarici AI inferensi və analitika göndərmir. Yerli kompüterdə saxlamağa hazır olmadığınız məxfi məlumatları daxil etməyin; maskalama tam zəmanət vermir.

## Məlumat, yeniləmə və silmə

Proqram faylları istifadəçi profilindən ayrıdır. Yazıla bilən profil `%LOCALAPPDATA%\ReLens AI` qovluğundadır; `history\relens.sqlite3`, `knowledge\v1` və iş faylları burada saxlanır. Xam cavabların saxlanması standart olaraq **sönülüdür**. Parametrlər, saxlanmış müqayisələr və AI işləri siz silənədək profildə qalır.

Ehtiyat nüsxə üçün **Stop and exit** seçin, prosesin bağlanmasını gözləyin və bütün `%LOCALAPPDATA%\ReLens AI` qovluğunu təhlükəsiz yerə köçürün. Nüsxədə həssas məlumat ola bilər. Yeniləmə zamanı proqramı dayandırın, profilin nüsxəsini saxlayın, yeni arxivi **ayrı** qovluğa açın və yeni exe-ni başladın. Proqram qovluqlarını birləşdirməyin və profili əllə üzərinə yazmayın. Yeniləmə uğursuz olarsa, onu dayandırıb əvvəlki proqram qovluğunu toxunulmamış profillə açın. Zədələnmiş profil avtomatik bərpa edilmir; faylları dəyişməzdən əvvəl dəstək alın.

Silmək üçün proqramı dayandırın və açılmış proqram qovluğunu silin. Bu, tarixçəni qorumaq üçün profili saxlayır. Yerli tarixçə, parametrlər və bilik bazasını qəsdən silmək istəyirsinizsə, ayrıca `%LOCALAPPDATA%\ReLens AI` qovluğunu silə bilərsiniz. Başqa işlər üçün quraşdırılmış Ollama və modelləri ayrıca idarə edin.

## Problemlərin həlli

- **Profil artıq istifadə olunur:** açıq ReLens pəncərəsinə qayıdın və ya digər prosesi dayandırın.
- **Ollama yoxdur və ya dayanıb:** deterministik müqayisə işləyir. Ollama-nı başladıb **Retry AI** seçin.
- **Model yoxdur və ya uyğun deyil:** model adlarını və digest vəziyyətini yoxlayın. Dəyişmiş model üçün uyğun gələcək paket tələb olunur; avtomatik endirmə və yenidən indeksləmə yoxdur.
- **Seed və ya profil natamam/zədəlidir:** ehtiyat nüsxə saxlayın və yayımlayan tərəflə əlaqə saxlayın. Proqram mövcud tarixçəni və bilik bazasını gizlicə əvəz etmir.
- **Brauzer açılmır:** pəncərədəki ünvanı köçürüb brauzerə yapışdırın. Server yalnız `127.0.0.1` üzərində işləyir; 8000 portu tutulubsa başqa yerli port seçə bilər.
- **Windows exe-ni bloklayır:** mənbəni və SHA-256 dəyərini yayımlayan tərəflə yoxlayın və cihaz siyasətinə əməl edin. İmzalama və təmiz kompüter sınağı bu özəl namizəd üçün hələ tamamlanmayıb.

Yalnız yoxlamağa icazəniz olan sistemlərin cavablarından istifadə edin. Deterministik sübutu, mənbə parçalarını, rədd xəbərdarlıqlarını və AI şərhini ayrı qiymətləndirin. Son insan yoxlaması sizin məsuliyyətinizdir.
