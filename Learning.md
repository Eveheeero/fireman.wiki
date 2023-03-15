# Learning

## Snowman

> Snowmman의 파싱 방법은 두가지로 나뉠 수 있습니다.
>
> - CLI(nocode)
> - GUI

### CLI(nocode)

> 1 ~ 5단계까지는 아키텍쳐가 뭔지, 인스트럭션이 뭔지 뽑아내는 과정, 캡스톤라이브러리와 goblin라이브러리로 대체 가능

1. 명령줄에 들어온 인자 파싱
2. nc::core::Driver::parse 를 사용해 모든 입력값에 대한 파싱 진행
   > nc::core::Driver::parse(context, filename);
   >
   > nc/core/mangling/Driver.cpp::parse(Context &context, const QString &filename)
   1. 파일 열기
   2. 여러 아키텍쳐(pe, mach-o, le, elf)의 파서 가져오기
      > foreach (const input::Parser *parse, input::ParserRepository::instance()->parsers())
      >
      > nc/core/input/ParserRepository.cpp::instance(), createInstance()
      >
      > 파서 - nc/input/??/??Parser.cpp
   3. 어떤 파서로 프로그램을 분석할 수 있는지 확인 (각 파서에 맞는 데이터를 가지고있는지 확인, doCanParse 함수를통해 확인)
      > parser->canParse(&source)
      >
      > ??Parser->doCanParse(QIODevice *source) 이용해 각각 포맷 별 타입 확인
   4. 정적 정보 파싱, context.image()에 프로그램 바이너리가 있는 것으로 추측
      > suitableParser->parse(&source, context.image().get(), context.logToken());
      >
      > nc/core/input/Parser.cpp -> nc/input/??/??Parser.cpp::doParse()
      1. 이미지 헤더 파싱으로 아키텍쳐 확인
      2. 32비트인지 64비트인지 확인
      3. 비트에 맞는 파싱 진행
         > ??ParserImpl(source, image, log).parse<??>();
         >
         > nc/input/??/??Parser.cpp::??ParserImpl::parse()
         1. 파일 헤더 파싱
         2. 추가 헤더 파싱
         3. 섹션 파싱
         4. 심볼 파싱
         5. import 파싱
         6. reloc 파싱
         7. exports 파싱
3. 섹션 및 심볼 출력 (옵션)
4. 정상적이면 디스어셈블 진행
   > nc::core::Driver::disassemble(context); (from과 to가 정해졌으면 nc::core::Driver::disassemble(context, section, from_addr, to_addr);)
   >
   > nc/core/Driver.cpp::disassemble(Context &context)
   >
   > 섹션별 disassemble(context, section);
   >
   > disassemble(context, section, 섹션시작주소, 섹션끝주소);
   >
   > disassemble(Context &context, const image::ByteSource *source, ByteAddr begin, ByteAddr end)
   context.image()->platform().architecture() (nc/core/arch/Architecture.h를 상속받은 nc/arch/??Architecture.cpp) ->createDisassembler() (nc/core/arch/Disassembler.cpp) ->disassemble() 을 통해 디스어셈블 실행
5. 인스트럭션 출력 (옵션)
   > openFileForWritingAndCall(instructionsFile, [&](QTextStream &out) { context.instructions()->print(out); });
6. 디컴파일
   > nc::core::Driver::decompile(context);
   >
   > context.image()->platform().architecture()->masterAnalyzer()->decompile(context);
   >
   > nc/arch/??/??MasterAnalyzer.cpp가 생성됨, 이후 nc/core/MasterAnalyzer와 번갈아가면서 수행

### GUI

...

## xAnalyzer

## Radare2 (?)

## Ghidra (?)
