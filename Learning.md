# Snowman

> Snowmman의 파싱 방법은 두가지로 나뉠 수 있습니다.
> - CLI(nocode)
> - GUI

## CLI(nocode)

1. 명령줄에 들어온 인자 파싱
2. nc::core::Driver::parse 를 사용해 모든 입력값에 대한 파싱 진행 (nc/core/mangling/Driver.cpp에서 진행)
   1. 파일 열기
   2. 여러 아키텍쳐(pe, mach-o, le, elf)의 파서 가져오기 (nc/input/core/input/ParserRepository.cpp에서 생성, 각 파서는 nc/input/??/??Parser.cpp에 존재)
   3. 어떤 파서로 프로그램을 분석할 수 있는지 확인 (각 파서에 맞는 데이터를 가지고있는지 확인, doCanParse 함수를통해 확인)
      > (알맞는 파서가 없으면 오류)
   4. parser.parse 로 파싱 진행, context.image()에 프로그램 소스가 있는 것으로 추측
      > 이후 로직은  nc/core/input/Parser.cpp을 거쳐 nc/input/??/??Parser.cpp의 doParse()에서 진행된다.
      1. 이미지 헤더 파싱으로 아키텍쳐 확인
      2. 32비트인지 64비트인지 확인
3. 섹션 및 심볼 출력
4. 정상적이면 디스어셈블 진행 (자세 설명 필요)

## GUI

...

# xAnalyzer
# Radare2 (?)
# Ghidra (?)