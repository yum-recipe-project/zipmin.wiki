		// 권한 없는 사용자의 접근 (괸리자 권한)
		String username = SecurityContextHolder.getContext().getAuthentication().getName();
		if (!userService.readUserByUsername(username).getRole().equals(Role.ROLE_ADMIN.name())) {
			System.err.println();
		    throw new ApiException(MegazineErrorCode.MEGAZINE_FORBIDDEN);
		}
<img width="619" height="575" alt="스크린샷 2025-08-08 오후 11 30 59" src="https://github.com/user-attachments/assets/bec7959d-4edc-47a5-a9d0-353dfa14ce6f" />
