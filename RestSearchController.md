```java
@RestController //화면 전환 이뤄지지 않음
@RequiredArgsConstructor
@Slf4j
@RequestMapping("/search/*")
public class RestSearchController {

    private final AdminService adminService;

    //판매자 관리 페이지 기간별,조건별 전체 검색
    @GetMapping("/sellers/{page}")
    public Map<String, Object> searchSelect(SearchVo searchVo, @PathVariable("page") int page) {
        System.out.println("==============판매자 검색 페이징 진입==============");
        System.out.println(searchVo);
        Criteria criteria = new Criteria(page, 10);
        System.out.println(criteria+"=============");
        PageVo pageVo = new PageVo(criteria, adminService.sellerGetTotal(searchVo));
        List<SellerDto> sellerList = adminService.searchSelect(searchVo, criteria);

        System.out.println("===============판매자 검색 페이징 서비스 완료=============");
        Map<String, Object> sellerMap = new HashMap<>();
        sellerMap.put("pageVo",pageVo);
        sellerMap.put("sellerList",sellerList);
        return sellerMap;
    }


    //판매자 영업 상태 수정기능
    @PatchMapping("/{sellerStatus}")
    public void statusModify(@PathVariable("sellerStatus") int sellerStatus,
                             @RequestBody SellerDto sellerDto) {
        sellerDto.setSellerStatus(sellerStatus);
        adminService.statusModify(sellerDto);

    }
```