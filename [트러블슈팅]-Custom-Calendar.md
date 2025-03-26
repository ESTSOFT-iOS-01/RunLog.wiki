# 문제
커스텀 캘린더를 구현해야 하는데 자료를 검색해보니까 다들 FSCalendar라는 라이브러리를 썼다.
이것을 보고 내가 정말 이라이브러리가 필요한지에 대한 고민을 했는데,, 우리 프로젝트에서는 투머치라고 생각을 했다 !
그래서 CollectionView로 직접 구현을 시작했다.

<br>

# 원인분석
일단 투머치라고 생각한 이유는 위아래 상하 스크롤이 아니라 한 뷰에 하나의 달력만 표시해주기 때문에 별도의 라이브러리를 쓰지 않고도 이 날짜 데이터셋을 내가 직접 만들어주어도 성능상 괜찮을 것 같다는 생각을 했다. 데이터 바인딩 및 UI 업데이트만 잘해준다면 오류도 별로 없을 것이라 생각했다.

<br>

# 시도한 해결책 보다는 ..구현 로직

1. ViewController에서는 현재 보고있는 캘린더의 년도 월의 정보를 가지고 있는다
2. 현재 월의 날짜를 계산해서 시작하는 요일만큼 앞에 공백을 주고 월말까지 Day를 생성
(ex: 1일이 월요일에 시작하는 경우 [””, “1”, “2”] 이런식으로 들어 갈 수 있게)
3. 배열을 기반으로 CollectionView Cell 생성
4. 결과는 ..? 성공

<br>

# 결론
중간에 cell의 크기를 잡는데 애를 많이 먹었는데,, 알고보니 내가 LayoutFlowDelegate를 채택하지 않아서 생긴 문제였다.. 그이외에는 딱히 별다른 문제는 없었던것 같다. 업데이트하는 타이밍도 Combine을 활용하니 "데이터를 받아왔을때 뷰를 보여주기" 이런식으로 직관적으로 바인딩이 되어서 힘들지 않았다.

아래는 간략하게 내코드를 첨부하겠다!
```swift
//
//  CalendarViewController.swift
//  RunLog
//
//  Created by 신승재 on 3/16/25.
//

import UIKit
import SnapKit
import Then
import Combine

final class CalendarViewController: UIViewController {
    
    // MARK: - Properties
    private let calendarView = CalendarView()
    private let viewModel: LogViewModel
    
    // 화면에 표시되고 있는 달력을 관리하는 변수
    private var currentKeyIndex = 0
    private var currentMonthDays: [CalendarDay] = []
    
    private var cancellables = Set<AnyCancellable>()
    
    
    // MARK: - Init
    init(viewModel: LogViewModel) {
        self.viewModel = viewModel
        super.init(nibName: nil, bundle: nil)
    }
    
    required init?(coder: NSCoder) {
        fatalError("init(coder:) has not been implemented")
    }
    
    // MARK: - Lifecycle
    override func viewDidLoad() {
        super.viewDidLoad()
        setupUI()
        setupCollectionView()
        bindGesture()
        bindViewModel()
    }
    
    
    // MARK: - Setup UI
    private func setupUI() {
        // UI 요소 추가
        view.addSubview(calendarView)
        calendarView.snp.makeConstraints {
            $0.edges.equalToSuperview()
        }
        
        // 랜덤 멘트 설정
        let randomMotivation = Constants.MotivationMessage.random
        calendarView.walkImage.image = UIImage(
            named: randomMotivation.icon.name
        )
        calendarView.bottomLabel.text = randomMotivation.message
    }
    
    private func setupCollectionView() {
        calendarView.collectionView.dataSource = self
        calendarView.collectionView.delegate = self
    }
    
    
    // MARK: - Bind Gesture
    private func bindGesture() {
        calendarView.leftArrowButton.publisher
            .sink { [weak self] _ in
                guard let self = self else { return }
                let keys = self.viewModel.output.sortedKeys.value
                let newIndex = self.currentKeyIndex + 1
                
                guard newIndex >= 0 && newIndex < keys.count else { return }
                
                self.updateCalendar(newIndex: newIndex)
                self.updateArrowButtons()
            }.store(in: &cancellables)
        
        calendarView.rightArrowButton.publisher
            .sink { [weak self] _ in
                guard let self = self else { return }
                let keys = self.viewModel.output.sortedKeys.value
                let newIndex = self.currentKeyIndex - 1
                
                guard newIndex >= 0 && newIndex < keys.count else { return }
                
                self.updateCalendar(newIndex: newIndex)
                self.updateArrowButtons()
            }.store(in: &cancellables)
    }
    
    // MARK: - Bind ViewModel
    private func bindViewModel() {
        viewModel.output.nickname
            .receive(on: DispatchQueue.main)
            .sink { [weak self] name in
                self?.calendarView.nicknameLabel.text = "\(name) 님,"
            }.store(in: &cancellables)
        
        viewModel.output.sortedKeys
            .receive(on: DispatchQueue.main)
            .sink { [weak self] keys in
                guard let self = self else { return }
                let month = viewModel.output.sortedKeys.value.first ?? Date()
                self.currentMonthDays = generateDaysFor(date: month)
                calendarView.calendarTitleLabel.text = month.formattedString(
                    .yearMonthShort
                )
                self.calendarView.collectionView.reloadData()
                self.updateArrowButtons()
                
            }.store(in: &cancellables)
    }
}

extension CalendarViewController {
    // 캘린더 업데이트 함수
    private func updateCalendar(newIndex: Int) {
        let keys = viewModel.output.sortedKeys.value
        currentKeyIndex = newIndex
        currentMonthDays = generateDaysFor(date: keys[newIndex])
        calendarView.calendarTitleLabel.text = keys[newIndex].formattedString(.yearMonthShort)
        calendarView.collectionView.reloadData()
    }

    // 버튼 상태 업데이트 함수
    // TODO: 리팩토링~
    private func updateArrowButtons() {
        let sortedKeysCount = viewModel.output.sortedKeys.value.count
        let isLeftEnabled = currentKeyIndex + 1 < sortedKeysCount
        let isRightEnabled = currentKeyIndex - 1 >= 0
        
        calendarView.leftArrowButton.isEnabled = isLeftEnabled
        calendarView.leftArrowButton.tintColor = isLeftEnabled ? .Gray000 : .Gray200

        calendarView.rightArrowButton.isEnabled = isRightEnabled
        calendarView.rightArrowButton.tintColor = isRightEnabled ? .Gray000 : .Gray200
    }
    
    // date를 기반으로 그 달의 days를 만들어내는 함수
    // TODO: 리팩토링~
    private func generateDaysFor(date: Date) -> [CalendarDay] {
        let calendar = Calendar.current
        let components = calendar.dateComponents([.year, .month], from: date)
        
        guard let firstDayOfMonth = calendar.date(from: components),
              let totalDays = calendar.range(of: .day, in: .month, for: firstDayOfMonth)?.count else {
            return []
        }
        
        let firstWeekday = calendar.component(.weekday, from: firstDayOfMonth)
        var calendarDays: [CalendarDay] = []
        
        // 현재 month에 해당하는 log 가져오기
        let dayLogs = viewModel.output.groupedDayLogs.value[date] ?? []
        let unit = viewModel.output.distanceUnit.value
        
        // 비어있는 날짜 채우기
        for _ in 0..<(firstWeekday - 1) {
            calendarDays.append(CalendarDay(day: 0, heartBeatCount: 0))
        }
        
        // 날짜 채우기 + heartBeatCount 계산
        for day in 1...totalDays {
            let matchingLogs = dayLogs.filter {
                calendar.component(.day, from: $0.date) == day
            }
            
            var heartBeatCount = 0
            if let log = matchingLogs.first {
                let distance = log.totalDistance
                if distance == 0 {
                    heartBeatCount = 0
                } else if distance < unit * (1.0 / 3.0) {
                    heartBeatCount = 1
                } else if distance < unit * (2.0 / 3.0) {
                    heartBeatCount = 2
                } else {
                    heartBeatCount = 3
                }
            }
            
            calendarDays.append(CalendarDay(day: day, heartBeatCount: heartBeatCount))
        }
        
        return calendarDays
    }
}

extension CalendarViewController: UICollectionViewDelegate, UICollectionViewDataSource, UICollectionViewDelegateFlowLayout {
    func collectionView(
        _ collectionView: UICollectionView,
        numberOfItemsInSection section: Int
    ) -> Int {
        return currentMonthDays.count
    }
    
    func collectionView(
        _ collectionView: UICollectionView,
        cellForItemAt indexPath: IndexPath
    ) -> UICollectionViewCell {
        let cell = collectionView.dequeueReusableCell(
            withReuseIdentifier: CalendarViewCell.identifier,
            for: indexPath
        ) as! CalendarViewCell
        let dayInfo = currentMonthDays[indexPath.row]
        cell.configure(day: dayInfo.day, heartBeatCount: dayInfo.heartBeatCount)
        return cell
    }
    
    func collectionView(
        _ collectionView: UICollectionView,
        didSelectItemAt indexPath: IndexPath
    ) {
        guard currentMonthDays[indexPath.row].heartBeatCount > 0 else { return }

        let key = viewModel.output.sortedKeys.value[currentKeyIndex]
        let calendar = Calendar.current

        // 1. key에서 year, month 꺼내기
        let components = calendar.dateComponents([.year, .month], from: key)

        // 2. day 붙이기
        var finalComponents = components
        finalComponents.day = currentMonthDays[indexPath.row].day

        // 3. 최종 Date 만들기
        if let date = calendar.date(from: finalComponents) {
            viewModel.send(.cellTapped(date: date))
        }
    }
    
    func collectionView(
        _ collectionView: UICollectionView,
        layout collectionViewLayout: UICollectionViewLayout,
        sizeForItemAt indexPath: IndexPath
    ) -> CGSize {
        
        let width = collectionView.bounds.width / 7
        let height = collectionView.bounds.height / 6
        return CGSize(width: width, height: height)
    }
    
    func collectionView(
        _ collectionView: UICollectionView,
        layout collectionViewLayout: UICollectionViewLayout,
        minimumLineSpacingForSectionAt section: Int
    ) -> CGFloat {
        return 0
    }

    func collectionView(
        _ collectionView: UICollectionView,
        layout collectionViewLayout: UICollectionViewLayout,
        minimumInteritemSpacingForSectionAt section: Int
    ) -> CGFloat {
        return 0
    }
}
```