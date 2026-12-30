[English](README.md) | Türkçe

# Qwen4

<div style="text-align: center">
  <p align="center">
    <a href="https://chat.qwen.ai/">💜 Qwen Studio</a> |
    <a href="https://huggingface.co/Qwen">🤗 Hugging Face</a> | 
    <a href="https://modelscope.cn/organization/qwen">🤖 ModelScope</a> | 
    <a href="https://github.com/QwenLM/Qwen/blob/main/assets/wechat.png">💬 WeChat (微信)</a> |
    <a href="https://discord.gg/CV4E9rpNSD">🫨 Discord</a>   
  </p>
</div>

Qwen4'ün GitHub deposuna hoş geldiniz.

## Giriş

### Qwen4

Qwen4 açık model serisi, Qwen4-Max'in mimarisini ve eğitim tekniklerini paylaşır; bu ultra seyrek amiral gemimiz, uzun ufuklu ajan uygulamaları ve verimli çıkarım için tasarlanmış olup Qwen3.8-Flash-Next üzerine inşa edilmiştir.

Qwen4 şu geliştirmeleri sunar:

- **Verimli model mimarisi tasarımı**: Doğrusal dikkat ile seyrek dikkatin hibriti üzerine kurulan Qwen4 mimarisi, uzun dizi senaryolarında olağanüstü verimlilik sağlar — daha hızlı çıkarım ve belirgin biçimde azaltılmış önbellek ayak izi ile yerel 1,000,000 token bağlam penceresi sunar. n-gram gömmeleriyle birleştiğinde mimari, ek hesaplama veya hızlandırıcı bellek yükü olmadan model kalitesini artırır.

- **Belirgin biçimde güçlendirilmiş uzun ufuklu ajan yetenekleri**: Gerçek dünyadaki üretkenlik neredeyse her sektörü ve mesleği kapsar. Qwen4'ün geliştirilmesi boyunca bilgi işçiliğinin iş akışlarına derinlemesine indik, modelin bilgi ve yetenek sınırlarını sürekli genişlettik ve gerçekten yetkin bir iş asistanı olma hedefiyle, sürdürülen ve uzun vadeli görev teslimi gerektiren senaryolarda önemli ilerleme kaydettik. Qwen4 ayrıca ön yüz geliştirme, 3D modelleme ve profesyonel yazılım ve araçlarla oyun geliştirme gibi görsel ve yaratıcı çıktılara yönelik kodlamada daha güçlü performans sunar.

- **İyileştirilmiş token verimliliği**: Qwen4, görev tamamlamanın toplam maliyetini önemli ölçüde düşürür. Görevler daha az etkileşim turu gerektirir ve her turda düşünme, tüm çaba düzeylerinde belirgin biçimde daha özlüdür; düzeyler artık birbirinden açıkça daha iyi ayrılır. Çıkarım verimliliğindeki mimari kazanımlarla birlikte görevler daha hızlı ve daha düşük maliyetle tamamlanır.

### Qwen3.8-Flash-Next

Bu sürümde **Qwen3.8-Flash-Next** ağırlıklarını açıyoruz; bu, **Qwen4**'te kullanılan mimarinin erken bir önizlemesi olarak da işlev gören çok kipli bir MoE modelidir.
[Qwen3-Next](https://qwen.ai/blog?id=qwen3-next)'in Qwen3.5 için üstlendiği rolün aynısını üstlenir:
o dönemde tanıtılan hibrit **Gated DeltaNet + Gated Attention** tasarımı, o zamandan beri Qwen3.5, Qwen3.6, Qwen3.7 ve Qwen3.8 serilerinde kullanılmaktadır.
Mimari değişiklikleri yine erken yayımlıyoruz; böylece topluluk, tam Qwen4 model ailesi bunların üzerine inşa edilmeden önce bunları inceleyebilir.

![Qwen3.8-Flash-Next Mimarisi](https://qianwen-res.oss-accelerate.aliyuncs.com/Qwen3.8-Flash-Next/architecture.png)

Qwen3.8-Flash-Next, modeli dört boyutta sistematik olarak yükseltir — **dikkat, artık bağlantı, gömme ve optimizasyon** — model yeteneğini artırırken hesaplama verimliliğini, model kapasitesini ve eğitim kararlılığını daha da iyileştirir:

- **Dikkat** Bir **GDN + QSA hibrit mimarisi**. Gated DeltaNet (GDN) geçmişi verimli biçimde sıkıştırır; **Qwen Sparse Attention (QSA)**, önemli bağlamı mikro blok ayrıntı düzeyinde seçmek için sıkıştırılmış hafif bir dizinleyici kullanır ve uzun dizilerde dikkat maliyetini önemli ölçüde azaltır.
- **Artık bağlantı** **Gated Residual (GR)**, artık akışını 4 kola genişletir ve okuma ile yazmaları dinamik bir kapıyla denetler; katmanlar arası bilgi akışını ve eğitim kararlılığını güçlendirir.
- **Gömme** **N-gram Embedding**, model kapasitesini çok az ek hesaplamayla ölçeklemek için yerel bağlamı kullanarak bir tabloya bakar; gömme tablosu ana makine belleğine alınabilir ve eşzamansız ön getirme yoluyla model hesaplamasıyla örtüştürülebilir.
- **Optimizasyon** **Muon optimizer** kullanılır; ortogonalleştirme doğruluğu, Muon ile AdamW arasındaki iş bölümü ve kaynaşık parametrelerin ayrılması etrafında iyileştirilmiş, ölçekleme yasası da yeni mimari için yeniden uyarlanmıştır.

Qwen3.8-Flash-Next, **125B** parametreli bir ana modele sahiptir; buna ek **51B** N-gram gömmesi eşlik eder ve token başına **6B** parametre etkinleştirilir.
Qwen3.7-Plus ile karşılaştırıldığında Qwen3.8-Flash-Next hem eğitim hem de çıkarım maliyetini önemli ölçüde düşürür — eğitim yalnızca yaklaşık 1/9 kadar sürer, yine de kodlama ve ofis görevlerinde üstün yetenekler sunar.

## Haberler

- 2026-12-04: Qwen4-35B-A3B artık [Hugging Face Hub](https://huggingface.co/collections/Qwen/qwen4) ve [ModelScope](https://www.modelscope.cn/collections/Qwen/Qwen4) üzerinde kullanılabilir. Model kartında daha fazlasını okuyun.
- 2026-08-26: Qwen3.8-Flash-Next'i yayımlıyoruz. Daha fazlasını [blog](https://qwen.ai/blog?id=qwen3.8-flash-next) yazımızda okuyun.

## Modeller

Resmi model ağırlıkları şu adreslerde yayımlanır:
- [🤗Hugging Face Hub](https://huggingface.co/Qwen): Çoğu LLM çerçevesi ve uygulaması, model kimliğini belirterek model dosyalarını Hugging Face Hub'dan otomatik indirmeyi destekler; örn. `Qwen/Qwen4-35B-A3B`.
  Model dosyalarını `huggingface download` veya `git clone` kullanarak elle de indirebilirsiniz.
  Lütfen model sayfasındaki yönergeleri izleyin.
- [🤖ModelScope](https://www.modelscope.cn/organization/Qwen): Hugging Face Hub'a erişemeyen kullanıcılar için ModelScope kullanmanızı şiddetle öneririz.
  Desteklenen çerçevelerde, `SGLANG_USE_MODELSCOPE=true` veya `VLLM_USE_MODELSCOPE=true` gibi ortam değişkenlerini ayarlayarak ModelScope'tan indirebilirsiniz.
  Model dosyalarını `modelscope download` veya `git clone` kullanarak elle de indirebilirsiniz.
  Lütfen model sayfasındaki yönergeleri izleyin.

## Karşılaştırmalar

### Qwen4 Açık Modelleri

![Qwen4-35B-A3B Karşılaştırma Sonuçları](https://qianwen-res.oss-cn-beijing.aliyuncs.com/qwen4-35ba3b/score.png)

### Qwen3.8-Flash-Next

Ayrıntılı değerlendirme sonuçları [Qwen3.8-Flash-Next blog](https://qwen.ai/blog?id=qwen3.8-flash-next) yazısında bildirilmiştir.

## Hızlı Başlangıç

### Resmi

Qwen4'ü resmi sitelerimizde deneyebilir ve ek özelliklerle yerel deneyimin keyfini çıkarabilirsiniz.

#### Qwen API

[QwenCloud](https://www.qwencloud.com), OpenAI ve Anthropic dahil çeşitli API belirtimleriyle uyumlu olan Qwen4 için birinci sınıf destek sağlar; böylece Qwen4'ü kendi uygulamalarınızda denemek sizin için kolaylaşır.

#### Qwen Code

[Qwen Code](https://qwen.ai/qwencode), Qwen modelleri için optimize edilmiş, terminal için açık kaynaklı bir yapay zeka ajanıdır. Büyük kod tabanlarını anlamanıza, sıkıcı işleri otomatikleştirmenize ve daha hızlı teslim etmenize yardımcı olur. Başlamak için [belgelerini](https://qwenlm.github.io/qwen-code-docs/) izleyin!

#### QwenWork

Qwen3.8-Flash-Next artık [QwenWork](https://qwenwork.ai) üzerindeki yeni kullanıma sunulan "Standard" modunu çalıştırıyor. QwenWork, Alibaba tarafından kullanıma sunulan tek duraklı bir yapay zeka çalışma platformudur. Başlamak için [belgelerini](https://docs.qwenwork.ai/product-introduction) izleyin!

### Yerel Kullanım

#### Hugging Face Transformers

[`transformers`](https://huggingface.co/docs/transformers), günümüz açık ağırlıklı LLM dünyasında model tanımlama çerçevesi olarak işlev görür.
Ayrıca LLM çıkarımı ve eğitimi için işlevler içerir. `transformers` içine sunum yeteneklerinin eklenmesi, yeni modelleri geliştirmenize entegre etmeyi çok daha kolaylaştırır. Daha fazla bilgi için [Serve CLI kılavuzuna](https://huggingface.co/docs/transformers/serve-cli/serving) bakın.

#### llama.cpp

[`llama.cpp`](https://github.com/ggml-org/llama.cpp), çok çeşitli donanımlarda en az kurulumla ve son teknoloji performansla LLM çıkarımını mümkün kılar.
llama.cpp, Qwen4'ü (metin ve görüntü) destekler.
Hugging Face Hub'da GGUF ile biten modelleri arayın.

#### MLX (Apple Silicon)

Apple Silicon üzerinde çalışıyorsanız, [`mlx-vlm`](https://github.com/Blaizzy/mlx-vlm) Qwen4'ü (görüntü + metin) destekler.
Orijinal kontrol noktaları uyumludur ve dönüştürülebilir.
Kullanıma hazır nicemlenmiş sürümler için Hugging Face Hub'da MLX ile biten modelleri de arayabilirsiniz.

#### Unsloth

[Unsloth](https://unsloth.ai), Qwen4 ve daha fazlası dahil LLM'leri ve difüzyon modellerini çalıştırmak ve eğitmek için yerel bir arayüz içerir.
Qwen4 nicemlemelerini Unsloth ile çalıştırmak için [Qwen4 kılavuzuna](https://unsloth.ai/docs/models/qwen4) bakın.

#### LiteRT-LM

[LiteRT-LM](https://github.com/google-ai-edge/LiteRT-LM), üretime hazır, yüksek performanslı bir LLM çalışma zamanıdır.
Qwen4'ü LiteRT-LM ile çalıştırmak için [Qwen4 kılavuzuna](https://huggingface.co/blog/litert-community/qwen4-in-litertlm) bakın.
Hugging Face Hub'da `.litertlm` biçimindeki modelleri de arayabilirsiniz.

### Dağıtım

Qwen4, üretim düzeyinde sunum için birden fazla çıkarım çerçevesi tarafından desteklenir.

#### SGLang

[SGLang](https://github.com/sgl-project/sglang), büyük dil modelleri ve görüntü-dil modelleri için hızlı bir sunum çerçevesidir.
SGLang, OpenAI uyumlu bir API hizmetiyle sunucu başlatmak için kullanılabilir.

[Qwen4-35B-A3B sunumu](https://docs.sglang.io/cookbook/autoregressive/Qwen/Qwen4-35B-A3B) için SGLang Cookbook'a bakın.

#### vLLM

[vLLM](https://github.com/vllm-project/vllm), LLM'ler için yüksek iş hacimli ve bellek açısından verimli bir çıkarım ve sunum motorudur.
vLLM, OpenAI uyumlu bir API hizmetiyle sunucu başlatmak için kullanılabilir.

[Qwen4-35B-A3B sunumu](https://recipes.vllm.ai/Qwen/Qwen4-35B-A3B) için vLLM Recipes'e bakın.

#### TokenSpeed

[TokenSpeed](https://github.com/lightseekorg/tokenspeed), ışık hızında bir LLM çıkarım motorudur.
TokenSpeed, OpenAI uyumlu bir API hizmetiyle sunucu başlatmak için kullanılabilir.

[Qwen4 sunumu](https://lightseek.org/tokenspeed/recipes/models#qwen4) için TokenSpeed Recipes'e bakın.

### İnce Ayar

Modellerinizi SFT, DPO, GRPO vb. ile ince ayar yapmak için [Unsloth](https://github.com/unslothai/unsloth), [Swift](https://github.com/modelscope/swift), [Llama-Factory](https://github.com/hiyouga/LLaMA-Factory) dahil eğitim çerçevelerini kullanmanızı öneririz.

## Lisans Sözleşmesi

Lütfen Hugging Face Hub veya ModelScope üzerinde model ağırlıklarıyla birlikte yayımlanan lisans dosyasına bakın.

## Atıf

Çalışmamızı yararlı bulursanız, bize atıf vermekten çekinmeyin.

```bibtex
@techreport{qwen2026design,
    title       = {On the Design of {Qwen3.8-Next} Architecture: Evaluation, Efficiency, and Training Stability},
    author      = {{Qwen Team}},
    institution = {Alibaba Group},
    month       = {August},
    year        = {2026}
}

@misc{qwen3.8flashnext,
    title  = {{Qwen3.8-Flash-Next}: A New Architecture, Towards Ultimate Cost-Efficiency},
    author = {{Qwen Team}},
    month  = {August},
    year   = {2026},
    url    = {https://qwen.ai/blog?id=qwen3.8-flash-next}
}

@misc{qwen4-35ba3b,
    title  = {{Qwen4-35B-A3B}},
    author = {{Qwen Team}},
    month  = {December},
    year   = {2026},
    url    = {https://huggingface.co/Qwen/Qwen4-35B-A3B}
}
```

## Bize Ulaşın

Araştırma ekibimize veya ürün ekibimize mesaj bırakmak isterseniz, [Discord](https://discord.gg/CV4E9rpNSD) veya [WeChat gruplarımıza](https://github.com/QwenLM/Qwen/blob/main/assets/wechat.png) katılın!
