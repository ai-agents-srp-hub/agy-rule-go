# Go 언어 개발 및 리팩토링 규칙 (Go Language Rules)

## 1. 개요 및 목적 (Context & Purpose)
Go 언어 기반 CLI 도구 및 라이브러리 패키지의 일관된 인터페이스 품질과 API 문서화 표준을 보장하고, 런타임 오류(패닉, `nil` 역참조, 고루틴 누수, 미처리 에러, 플랫폼 비호환 등)를 원천 차단하기 위한 개발 및 리팩토링 표준을 정의합니다.

## 2. 핵심 준수 사항 (Core Constraints)

### 2.1 실행 바이너리 및 자동완성(.completion) 파일 쌍 동시 생성
- 실행 가능한 Go CLI 도구를 신규 작성하거나 CLI 옵션·서브커맨드 구조를 변경할 때는 반드시 대응하는 Bash 자동완성 파일(`<도구명>.completion` 또는 `completion` 서브커맨드 출력)을 1:1 쌍으로 동시에 생성 및 현행화하십시오.

### 2.2 상단 헤더 메타데이터 및 섹션 분리 규격
- **사용자 정보 및 사용법 (User Information & Usage)**:
  - Go 소스 파일(`main.go` 등 진입점)과 `.completion` 파일 최상단에는 반드시 동일한 포맷의 메타데이터 헤더를 포함하십시오.
  - `@author`, `@title`, `@license`, `@since`, `@desc`(지원 OS 명시), `@installation` 항목을 누락 없이 작성하십시오.
  - `@title`은 기본 템플릿 문구를 지양하고 실제 도구/패키지의 기능과 역할을 정확히 반영하십시오.
- **Bash 자동완성 파라미터 설명 (Bash Completion Parameter Description)**:
  - `COMP_WORDS`, `COMP_CWORD`, `COMP_LINE`, `COMPREPLY` 및 `$1`, `$2`, `$3`에 대한 설명 섹션은 **오직 Bash 자동완성(`.completion`) 파일에만 작성**하십시오.
  - **Go 소스 파일(`.go`)에는 자동완성 파라미터 설명 섹션을 절대 포함하지 마십시오**.

### 2.3 파라미터 및 옵션 명명 규칙 (Long Option 전용, 엄격 준수)
- **Long Option 전용**: 모든 CLI 파라미터와 플래그는 반드시 이중 하이픈 기반의 **Long Option**(`--option`, `--file`, `--help`, `--target` 등)만 사용하십시오.
- **Short Option 절대 사용 금지**: 단일 하이픈 기반의 **Short Option(`-o`, `-f`, `-h` 등)은 일절 허용하지 않습니다**.
  - Go 표준 `flag` 패키지는 기본적으로 단일 하이픈(`-help`, `-file`)을 허용하므로, `--` 기반 Long Option만 파싱·허용하는 커스텀 파서 또는 `pflag` 등의 Long-only 구성을 사용하고 단일 하이픈 인자는 오류로 거부하십시오.
- **적용 범위 (예외 없음)**:
  - `printHelp()` / `Usage` 출력문 (`--help`만 허용, `-h` 배제)
  - CLI 인자 파싱 루프 및 플래그 정의
  - Bash 자동완성 스크립트(`.completion`) 후보 단어 목록
  - `README.md` 파라미터 명세 표 및 사용 예시

### 2.4 단계적 리팩토링 진행 원칙 (Phased Refactoring)
대형 또는 복잡한 Go 코드베이스를 리팩토링할 때는 문맥 유실과 회귀 버그를 방지하기 위해 다음 3단계를 순차적으로 진행하십시오:
1. **1단계: 패키지·타입·함수 분리 및 API 인터페이스 정의**:
   - 모놀리식 `main()` 코드를 단일 책임 원칙에 따라 패키지, 구조체, 인터페이스로 분리하고, Exported 심볼마다 표준 GoDoc 주석(`// <Name> ...`)을 선언하십시오.
2. **2단계: 핵심 비즈니스 로직 리팩토링**:
   - 데이터 처리 및 외부 명령/API 실행부를 구조화하고, `error` 래핑(`fmt.Errorf("...: %w", err)`) 및 조기 반환(Early Return) 패턴을 적용하십시오.
3. **3단계: 공통 예외 및 도움말 처리 결합**:
   - Long Option 전용 파싱 루프, `--help` 호출 분기, 표준 `printHelp()` 함수 연동 및 명시적 종료 코드(`os.Exit(0)` / `os.Exit(1)`) 처리를 결합하십시오.

### 2.5 Go 안정성 핵심 검증 기준 (Verification Criteria)
코드 작성 및 리뷰 시 다음 4가지 관점을 최우선으로 분석·검증하십시오:
1. **Go 표준 준수 및 크로스 플랫폼 이식성**:
   - `gofmt` 포맷팅과 `go vet` 정적 검사를 반드시 통과하십시오.
   - 경로 조합은 `filepath.Join`을 사용하고, OS별 동작 분기가 필요한 경우 빌드 태그 또는 파일 접미사(`_linux.go`, `_darwin.go`)를 활용하십시오.
2. **메모리·타입·동시성 안전성 점검**:
   - 포인터, 인터페이스, 맵, 슬라이스 접근 전 `nil` 안전성을 검증하고, 맵은 사용 전 반드시 초기화(`make`)하십시오.
   - 반환된 `error`를 `_`로 무시하지 말고 반드시 명시적으로 검사·처리하십시오.
   - 고루틴 실행 시 `context.Context` 취소 전파 및 `sync.WaitGroup` 등을 통해 고루틴 누수(Leak)를 원천 차단하십시오.
3. **함수별 반환값 및 입출력 규격 준수**:
   - 실패 가능한 함수는 마지막 반환값으로 `error`를 반환하십시오 (`main()`은 내부 `run() error`를 호출해 종료 코드를 일원화).
   - 데이터 반환용 표준 출력(`os.Stdout`)과 진단/오류 메시지용 표준 에러(`os.Stderr`)를 명확히 분리하십시오.
   - CLI 정상 종료 지점은 `os.Exit(0)`, 오류 종료 지점은 `os.Exit(1)`(또는 명시적 비영 코드)을 사용하십시오.
4. **버전 메타데이터 현행화 확인**:
   - 소스 파일 수정 후 커밋 전 `git diff` 단계에서 `FileVersion` 상수 및 연관 매뉴얼(`.1`) `.TH` 헤더의 버전이 당일 수정 횟수에 맞게 갱신되었는지 반드시 검증하십시오.

### 2.6 파일 버전 상수 선언 (FileVersion)
- **필수 선언**: Go 실행 진입점 및 주요 소스 파일 작성 시에는 불변 상수 `const FileVersion = "..."`를 반드시 지정하십시오. (패키지 내부 전용인 경우 `fileVersion` 또는 외부 노출이 필요한 경우 `FileVersion` 사용)
- **버전 형식**: 값은 `'년(4).월(2).일(2).순서'` (예: `2026.12.15.1`) 형태를 따릅니다.
- **순서 산정 기준**: `'순서'`는 동일한 파일에 대해 같은 날(`YYYY.MM.DD`)에 `commit`한 번호를 의미합니다 (당일 첫 번째 커밋이면 `1`, 두 번째 커밋이면 `2`).
- **수정 시 필수 점검 (재발방지)**:
  - 버그 수정·기능 개선 등 부분 편집 시에도 작업 계획 및 커밋 전 `git diff` 확인 단계에서 `FileVersion` 변경 포함 여부를 반드시 대조하며, 동일 날짜 내 재수정 커밋 시 순서(`N`)를 증가시키지 않은 상태의 커밋을 금지합니다.
  - **동반 파일(`.completion`, `man` 등) 수정 시에도 본체 버전 상승 필수**: 본체 Go 코드 변경 없이 자동완성(`.completion`) 등 동반 파일의 내용만 갱신하는 경우에도, 배포·버전 확인·동반 파일 동기화가 정상 추적될 수 있도록 본체 소스의 `FileVersion`과 연관 매뉴얼(`.1`) `.TH` 버전을 **반드시 함께 상승**시키십시오.
  - **`.completion` 파일 버전 동기화 필수**: 도구가 변경될 때 `bash completion`의 버전 주석도 동일한 값으로 변경되어야 합니다. `.completion` 파일은 현재 쉘에 `source`되므로 `readonly` 변수 충돌을 방지하기 위해 상단 헤더 주석 형태로 `# readonly SCRIPT_FILE_VERSION="..."`와 같이 본체와 동일한 값을 기록하십시오.

### 2.7 장시간 작업 및 원격 통신 실시간 진행 시각화 (필수)
- **필수 적용 대상**: 원격 API/네트워크 통신(`net/http` 등), 패키지/레지스트리 조회, 대용량 파일 처리 등 처리에 시간이 소요되는 모든 기능에는 **반드시** 회전 스피너(`⠋ ⠙ ⠹ ⠸ ⠼ ⠴ ⠦ ⠧ ⠇ ⠏`)와 경과 시간(`(Ns)`)을 실시간으로 갱신하여 진행 중임을 직관적으로 시각화하십시오.
- **표준 에러(`os.Stderr`) TTY 분리**: 표준 출력(`os.Stdout`) 파이프나 `--output` 보고서 파일이 제어문자로 오염되지 않도록, 반드시 `os.Stderr.Stat()`의 `os.ModeCharDevice` 비트로 대화형 터미널(`stderr` TTY) 여부를 판별한 경우에만 스피너를 출력하고 `--verbose` 디버그 로그와 충돌하지 않도록 제어하십시오.
- **단계별 상태 유지 및 안전 종료**:
  - 다단계/폴백 작업 시 각 단계의 진행 상태를 `진행 중...` → `✓ 완료` / `✗ 실패`로 구분 표시하고, 전체 항목 출력 전 임시 진행 줄을 깨끗이 정리(`\r\033[K`)하십시오.
  - `signal.NotifyContext` (`os.Interrupt`, `syscall.SIGTERM`)를 사용하여 시그널 수신 시 실행 중인 스피너 고루틴과 `time.Ticker`를 반드시 안전 종료하여 잔여 출력을 방지하십시오.

### 2.8 Go 소스 파일 명세 및 API 문서화 규격
1. **파일 명세 (File & Package Specification)**:
   - **파일명**: 소문자 스네이크 표기법(`snake_case.go`)을 사용하며, 단위 테스트 파일은 `<대상>_test.go`, OS별 구현 파일은 `<대상>_linux.go`, `<대상>_darwin.go` 형식을 따릅니다.
   - **패키지 주석**: 각 패키지의 대표 파일에는 `package <name>` 선언 직전에 `// Package <name> ...` 형식의 GoDoc 패키지 주석을 작성하십시오.
2. **구조체·인터페이스 (Struct & Interface — 클래스 역할)**:
   - **GoDoc 주석 필수**: 모든 Exported 구조체와 인터페이스는 `// <TypeName> ...`으로 시작하는 GoDoc 주석을 선언하여 역할, 불변식(Invariant), 동시성 안전성(goroutine-safe 여부)을 명시하십시오.
   - **인터페이스 설계**: 구현체가 아닌 호출자 측에 필요한 최소 메소드만 정의하는 작은 인터페이스를 선호하며, 단일 메소드 인터페이스는 `-er` 접미사(`Reader`, `Validator`, `Syncer`) 관용구를 준수하십시오.
3. **변수 및 상수 (Variables & Constants)**:
   - **네이밍 및 약어 일관성**: Exported는 `PascalCase`, Unexported는 `camelCase`를 사용하며, 두문자어/약어는 대소문자를 일관되게 통일하십시오(`ID`, `URL`, `HTTP`, `CLI`, `API` — 예: `userID`, `ParseCLIArgs`).
   - **불변성 우선 및 전역 변수 최소화**: 패키지 레벨 가변 전역 변수(`var`) 선언을 지양하고, 설정/메타데이터는 `const` 또는 구조체 필드로 캡슐화하십시오.
   - **센티넬 에러 규격**: Exported 패키지 에러 변수는 `Err` 접두사(`var ErrInvalidOption = errors.New(...)`)를 사용하고 GoDoc 주석을 작성하십시오.
4. **함수 및 메소드 (Functions & Methods)**:
   - **API 주석**: 모든 Exported 함수와 메소드는 `// <Name> ...`으로 시작하는 GoDoc 주석에 동작 요약, 주요 매개변수 의미, 반환값 및 발생 가능한 에러 조건을 명시하십시오.
   - **리시버(Receiver) 규격**: 리시버 이름은 타입명의 1~2글자 소문자 약어를 일관되게 사용하며(`this`, `self` 사용 금지), 상태를 변경하거나 크기가 큰 구조체는 포인터 리시버(`*T`)로 통일하십시오.
   - **매개변수 및 반환값 순서**: `ctx context.Context`는 항상 첫 번째 매개변수로, `error`는 항상 마지막 반환값으로 배치하십시오.

## 3. 코드 패턴 및 사례 (Good vs Bad Examples)

### 3.1 CLI 옵션 파싱 (Long Option 전용)

#### 올바른 패턴 (Good - Long Option 전용)
```go
type cliOptions struct {
	targetFile string
	verbose    bool
	showHelp   bool
}

func parseArgs(args []string) (cliOptions, error) {
	var opts cliOptions

	for i := 0; i < len(args); i++ {
		arg := args[i]
		switch arg {
		case "--file":
			if i+1 >= len(args) {
				return opts, fmt.Errorf("--file 옵션에는 파일 경로가 필요합니다")
			}
			opts.targetFile = args[i+1]
			i++
		case "--verbose":
			opts.verbose = true
		case "--help":
			opts.showHelp = true
		default:
			return opts, fmt.Errorf("알 수 없는 옵션입니다: %s", arg)
		}
	}

	return opts, nil
}
```

#### 지양해야 할 패턴 (Bad - Short Option 혼용 및 단일 하이픈 허용)
```go
// 위반: 표준 flag 패키지의 기본 파싱은 -f, -v, -h 등 Short Option을 허용함
var targetFile string
var verbose bool
flag.StringVar(&targetFile, "f", "", "대상 파일") // 위반: Short Option 제공
flag.BoolVar(&verbose, "v", false, "상세 로그")   // 위반: Short Option 제공
flag.Parse()
```

### 3.2 헤더 구조 차이 (Go Source vs Completion)

#### Go 소스 파일 헤더 (`main.go` 등) 예시
`./templates/go-file-header.go.tmpl` 파일을 사용합니다.

#### 자동완성 스크립트 헤더 (`<tool-name>.completion`) 예시
`./templates/completion-file-header.sh` 파일을 사용합니다.

### 3.3 파일·구조체·메소드·변수 API 문서화 및 에러 처리 (Good)
```go
// ErrEmptySource는 소스 파일 경로가 비어 있을 때 반환됩니다.
var ErrEmptySource = errors.New("소스 파일 경로가 비어 있습니다")

// FileCopier는 대상 디렉토리로 파일을 안전하게 복사하는 기능을 제공합니다.
// 이 타입은 불변 설정을 보유하므로 여러 고루틴에서 안전하게 공유할 수 있습니다.
type FileCopier struct {
	destDir string
}

// NewFileCopier는 지정된 대상 디렉토리를 사용하는 FileCopier 인스턴스를 생성합니다.
func NewFileCopier(destDir string) (*FileCopier, error) {
	if destDir == "" {
		return nil, fmt.Errorf("대상 디렉토리 경로가 비어 있습니다")
	}
	return &FileCopier{destDir: destDir}, nil
}

// Copy는 ctx 취소 신호를 존중하며 srcFile을 대상 디렉토리로 복사합니다.
// srcFile이 비어 있으면 ErrEmptySource를 반환합니다.
func (fc *FileCopier) Copy(ctx context.Context, srcFile string) error {
	if err := ctx.Err(); err != nil {
		return fmt.Errorf("작업이 취소되었습니다: %w", err)
	}
	if srcFile == "" {
		return ErrEmptySource
	}

	info, err := os.Stat(srcFile)
	if err != nil {
		return fmt.Errorf("소스 파일 확인 실패 (%s): %w", srcFile, err)
	}
	if info.IsDir() {
		return fmt.Errorf("디렉토리는 복사할 수 없습니다: %s", srcFile)
	}

	destPath := filepath.Join(fc.destDir, filepath.Base(srcFile))
	// ... 파일 복사 구현
	_ = destPath
	return nil
}
```

### 3.4 장시간 작업 진행 시각화 패턴 (Goroutine Progress Spinner)

#### 올바른 패턴 (Good)
```go
// StepSpinner는 대화형 터미널(stderr TTY) 환경에서 장시간 작업의 진행 상태와 경과 시간을 표시합니다.
type StepSpinner struct {
	label   string
	verbose bool
	startAt time.Time
	cancel  context.CancelFunc
	doneCh  chan struct{}
}

// StartStepSpinner는 지정된 레이블로 회전 스피너 고루틴을 시작합니다.
func StartStepSpinner(parentCtx context.Context, label string, verbose bool) *StepSpinner {
	sp := &StepSpinner{
		label:   label,
		verbose: verbose,
		startAt: time.Now(),
	}

	if !isStderrTTY() || verbose {
		return sp
	}

	ctx, cancel := context.WithCancel(parentCtx)
	sp.cancel = cancel
	sp.doneCh = make(chan struct{})

	go func() {
		defer close(sp.doneCh)
		frames := []string{"⠋", "⠙", "⠹", "⠸", "⠼", "⠴", "⠦", "⠧", "⠇", "⠏"}
		ticker := time.NewTicker(150 * time.Millisecond)
		defer ticker.Stop()

		idx := 0
		for {
			select {
			case <-ctx.Done():
				return
			case <-ticker.C:
				elapsed := int(time.Since(sp.startAt).Seconds())
				fmt.Fprintf(os.Stderr, "\r\033[K  \033[36m%s\033[0m %s: \033[2m진행 중... (%ds)\033[0m",
					frames[idx%len(frames)], sp.label, elapsed)
				idx++
			}
		}
	}()

	return sp
}

// Stop은 스피너 고루틴을 안전하게 종료하고 최종 상태 메시지를 출력합니다.
func (sp *StepSpinner) Stop(resultText string) {
	if sp.cancel != nil {
		sp.cancel()
		<-sp.doneCh
	}
	if resultText == "" {
		resultText = "완료"
	}
	if isStderrTTY() && !sp.verbose {
		elapsed := int(time.Since(sp.startAt).Seconds())
		fmt.Fprintf(os.Stderr, "\r\033[K  ✓ %s: %s (%ds)\n", sp.label, resultText, elapsed)
	}
}

func isStderrTTY() bool {
	stat, err := os.Stderr.Stat()
	if err != nil {
		return false
	}
	return (stat.Mode() & os.ModeCharDevice) != 0
}
```

## 4. 예외 및 주의사항 (Exceptions & Edge Cases)
- **외부 유틸리티 내부 호출**: Go 코드 내부(`exec.CommandContext`)에서 호출하는 외부 표준 명령어(예: `git status --porcelain`, `grep -q`) 고유의 인수는 해당 도구의 기본 CLI 문법을 준수하되, 작성하는 Go CLI 도구 자체의 인터페이스는 반드시 Long Option만을 제공해야 합니다.
- **자동완성 등록 경로**: 수동 등록 명령어를 문서화하지 말고, 시스템 표준 자동완성 설치는 항상 `scriptctl`에 위임하십시오.
